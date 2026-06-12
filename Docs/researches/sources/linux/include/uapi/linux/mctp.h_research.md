# Research: sources/linux/include/uapi/linux/mctp.h

## Purpose
This header defines the Management Component Transport Protocol socket ABI, addressing structures, tag flags, socket options, and ioctl payloads for tag allocation/drop.

## Important APIs/data structures
- `mctp_eid_t` is an 8-bit endpoint ID type.
- `struct mctp_addr`, `struct sockaddr_mctp`, and `struct sockaddr_mctp_ext` define base and extended socket addresses including network ID, EID, message type, tag, interface index, hardware address length, and hardware address.
- `struct mctp_fq_addr` combines local network ID and EID for routable identity.
- Constants define wildcard/null EIDs, tag mask/owner/preallocated flags, and extended-address socket option.
- `SIOCMCTPALLOCTAG*` and `SIOCMCTPDROPTAG*` ioctls use `struct mctp_ioc_tag_ctl` or `struct mctp_ioc_tag_ctl2`; the v2 form includes network and local EID.

## Control flow
Userspace creates MCTP sockets, binds/sends with MCTP sockaddr structures, may enable extended addressing, and allocates preallocated tags for request/response matching through ioctls. Tags allocated by the kernel are later dropped with the matching drop ioctl.

## Dependencies
The header depends on `linux/types.h`, `linux/socket.h`, and `linux/netdevice.h` for fixed types, socket family type, `SIOCPROTOPRIVATE`, `MAX_ADDR_LEN`, and interface concepts.

## Integration points
It integrates with platform management stacks, MCTP routing, network devices carrying MCTP, and userspace daemons that communicate with BMCs or components over EID-addressed messages.

## Risks
The original tag ioctl is deprecated for multi-network systems because it assumes a default network. Tag bits combine tag value and ownership/preallocation flags, so callers must preserve required bits when dropping. Extended sockaddr hardware address length must stay within `MAX_ADDR_LEN`.

## Test/build signals
Signals include socket address layout tests, bind/send/receive tests across network IDs, tag allocation/drop tests for both legacy and v2 ioctls, and extended-address socket option tests.
