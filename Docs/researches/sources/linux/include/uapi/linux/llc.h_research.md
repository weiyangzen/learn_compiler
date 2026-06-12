# Research: sources/linux/include/uapi/linux/llc.h

## Purpose
This header defines the userspace socket ABI for IEEE 802.2 LLC sockets, including address layout, socket options, SAP values, and packet metadata.

## Important APIs/data structures
- `struct sockaddr_llc` contains family, ARPHRD type, test/XID flag, SAP, MAC address, and padding to a fixed 16-byte socket address size.
- `enum llc_sockopts` defines socket options for retry count, packet size, acknowledge/P/reject/busy timers, transmit window, XID, and test mode.
- `LLC_OPT_MAX_*` macros provide upper bounds for option values.
- `LLC_SAP_*` constants enumerate common service access points including IP, SNAP, IPX, NetBEUI, OSI, discovery, and global SAP.
- `struct llc_pktinfo` carries destination SAP, source SAP, and destination MAC address.

## Control flow
Userspace creates LLC sockets, binds or connects with `sockaddr_llc`, configures LLC-specific options with setsockopt, and may inspect ancillary packet information through `llc_pktinfo`.

## Dependencies
The header depends on `linux/socket.h` and `linux/if.h` for socket family types and `IFHWADDRLEN`.

## Integration points
It integrates with the Linux LLC networking stack, link-layer protocols that use SAPs, legacy networking applications, and packet metadata paths.

## Risks
The fixed socket address size and MAC address length are ABI-sensitive. Many SAP assignments are legacy but cannot be reused. Option maximums and timer units must match kernel implementation. Applications should not assume every link-layer device supports LLC semantics.

## Test/build signals
Signals include socket address layout compile tests, bind/connect tests for LLC sockets, setsockopt/getsockopt validation for each option, and packet metadata tests that verify SAP and MAC fields.
