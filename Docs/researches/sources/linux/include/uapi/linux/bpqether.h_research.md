# Research: sources/linux/include/uapi/linux/bpqether.h

## Purpose
This UAPI header defines ioctl numbers and small request structures for the BPQETHER pseudo network device driver, historically used to carry AX.25/BPQ-style packet radio traffic over Ethernet-like devices.

## Important APIs/data structures
`SIOCSBPQETHOPT` and `SIOCSBPQETHADDR` are private device ioctls based on `SIOCDEVPRIVATE`. `struct bpq_ethaddr` carries destination and accepted Ethernet addresses. `SIOCGBPQETHPARAM` and `SIOCSBPQETHPARAM` expose Level 1 parameter get/set commands using `struct bpq_req`, which includes command, timing, squelch, and several unused legacy fields.

## Control flow
The header describes ioctl request payloads only. User space issues ioctl calls; the BPQETHER driver decodes the command number and reads or writes these structures.

## Dependencies
It includes `linux/if_ether.h` for `ETH_ALEN` and private socket ioctl bases.

## Integration points
Network configuration tools or packet-radio utilities include this header when configuring BPQETHER addresses or parameters. The structures integrate with the networking ioctl path rather than netlink.

## Risks
Several fields are explicitly unused but preserved for compatibility, so consumers must not infer full driver support from their presence. Private ioctl numbers are legacy ABI and can be hard to validate across old tooling.

## Test/build signals
Compile checks should verify inclusion with networking headers. Functional signals would be ioctl tests against a BPQETHER-capable kernel, especially round-tripping `bpq_ethaddr` and observing that unsupported option fields are ignored or rejected consistently.
