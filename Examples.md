# Examples

Here are some working examples showing some ways in which the container can be used.

### SOCKS5 proxy accessible from the LAN
Note that the `socks-proxy` container essentially inherits the network stack of the `vpn` container, so things like `ports` are set on the `vpn` container itself.
```
version: '3'
services:
    vpn:
        image: thrnz/docker-wireguard-pia
        volumes:
            - pia-dat:/pia
        ports:
            - 1080:1080
        cap_add:
            - NET_ADMIN
        environment:
            - LOCAL_NETWORK=192.168.1.0/24
            - LOC=swiss
            - USERNAME=xxxx
            - PASSWORD=xxxx
        sysctls:
            - net.ipv4.conf.all.src_valid_mark=1

    socks-proxy:
        image: serjs/go-socks5-proxy
        network_mode: "service:vpn"

volumes:
    pia-dat:
```