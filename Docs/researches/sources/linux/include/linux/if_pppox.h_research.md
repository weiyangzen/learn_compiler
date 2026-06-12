# Research: sources/linux/include/linux/if_pppox.h

## Purpose
This header defines the kernel-side generic PPP-over-X socket model, including PPPoE/PPTP socket private state, protocol registration, ioctl dispatch hooks, and socket state constants.

## Important APIs/Data Structures
`pppoe_hdr()` accesses a PPPoE header at the SKB network header. `struct pppoe_opt` stores associated netdevice, ifindex, peer address, and PADT work item. `struct pptp_opt` tracks source/destination PPTP addresses and sequence/ack state. `struct pppox_sock` embeds `struct sock` first, a PPP channel, hash linkage, protocol-specific union, and protocol number. `struct pppox_proto` defines create/ioctl callbacks and owner. Registration, unregistration, unbind, and ioctl functions are declared.

## Control Flow
Protocol modules register a `pppox_proto` by protocol number. Socket creation/ioctl paths dispatch through these callbacks. `pppox_sk()` converts a generic sock pointer back to the containing PPPoX socket.

## Dependencies
It depends on interface, netdevice, PPP channel, SKB, workqueue, socket, and PPPoX UAPI headers.

## Integration Points
PPPoE, PPTP, and generic PPP channel code use this header to bind protocol sockets into the PPP core and netdevice lifecycle.

## Risks
`struct sock` must remain first in `pppox_sock`. RCU hash linkage and work item lifetime need careful synchronization. Device references in PPPoE state must track interface removal.

## Test/Build Signals
Signals include PPPoE/PPTP builds, socket create/bind/connect/ioctl tests, PADT handling, and lockdep/RCU checks during device teardown.
