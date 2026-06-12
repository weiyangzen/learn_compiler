# Research: sources/linux/include/uapi/linux/phonet.h

## Purpose
This header defines the Phonet socket UAPI, including protocol numbers, socket options, ioctl numbers, packet/message headers, socket address layout, and helpers for Phonet object/address/port encoding.

## Important APIs/Data Structures
Protocol constants include transport auto-selection, datagram Phonet, and pipe. Socket options cover encapsulation, ifindex, handle, and initial state. `struct phonethdr` is the packed Phonet protocol header. `struct phonetmsg` is a common payload header with base and extended forms. `struct sockaddr_pn` stores family, object, device/address bits, resource, and padding to `struct sockaddr` size. Inline helpers encode and decode object handles and set/get address, port, object, and resource fields.

## Control Flow
Userspace creates Phonet sockets, configures options or protocol-private ioctls, fills `sockaddr_pn`, and exchanges Phonet packets. The inline helpers compose the split address/port representation: address uses the high bits of `spn_dev`, while port uses low bits of `spn_dev` plus `spn_obj`.

## Dependencies
The header includes `<linux/types.h>` and `<linux/socket.h>`. It uses `__kernel_sa_family_t`, `struct sockaddr`, big-endian length fields, and packed layouts.

## Integration Points
This ABI integrates with Nokia Phonet protocol sockets, pipe mode, resource routing, and protocol-private socket ioctls such as object lookup, pipe enable, resource add, and resource delete.

## Risks
Address and port share fields, so callers should use the helper functions rather than open-code bit manipulation. Packed network headers require careful alignment handling. Extended message resource IDs use a different union layout from base messages.

## Test/Build Signals
Build tests should compile helper functions and socket address layout. Runtime tests require Phonet support and should validate bind/connect address encoding, socket options, resource routing ioctls, and round-trip helper encode/decode behavior.
