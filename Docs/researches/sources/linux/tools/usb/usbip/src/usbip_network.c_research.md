# Research: sources/linux/tools/usb/usbip/src/usbip_network.c

## Purpose

`usbip_network.c` implements TCP connection helpers, socket options, fixed-length send/receive, byte-order conversion, and common USB/IP PDU headers.

## Important APIs/Data Structures

`usbip_setup_port_number()`, pack helpers for integers/device/interface, `usbip_net_recv()`, `usbip_net_send()`, `usbip_net_send_op_common()`, `usbip_net_recv_op_common()`, socket option helpers, and `usbip_net_tcp_connect()` are the main APIs.

## Control Flow

Callers set or use the global port, connect to a host through `getaddrinfo()`, exchange packed `op_common` headers, and use `usbip_net_xmit()` to transfer exact PDU sizes.

## Dependencies

It depends on sockets, netdb, TCP/IP headers, optional config for libwrap users, and shared usbip protocol structures.

## Integration Points

Both client commands and `usbipd` share this file for protocol transport.

## Risks

`usbip_setup_port_number()` logs invalid values but leaves the previous port active. `usbip_net_xmit()` treats EOF, errors, and zero-length progress uniformly as failure.

## Test/Build Signals

Runtime signals include successful TCP connects, correct protocol version checks, and no unexpected PDU/status errors.
