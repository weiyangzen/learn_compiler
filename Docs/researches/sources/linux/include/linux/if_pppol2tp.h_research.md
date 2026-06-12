# Research: sources/linux/include/linux/if_pppol2tp.h

## Purpose
This header is the kernel wrapper for PPP over L2TP definitions. It supplies the includes needed by PPPoL2TP implementation code and imports the public socket/address definitions.

## Important APIs/Data Structures
No new kernel structures or functions are declared here. It includes IPv4 and IPv6 address headers plus `uapi/linux/if_pppol2tp.h`, where the user-visible PPPoL2TP socket definitions live.

## Control Flow
There is no control flow in this header. Its role is compile-time composition: implementation files include it to obtain the correct L2TP address and socket data definitions.

## Dependencies
Dependencies are `linux/in.h`, `linux/in6.h`, and the PPPoL2TP UAPI header.

## Integration Points
The PPP over L2TP socket implementation includes this header to align kernel code with RFC 2661 PPPoL2TP socket ABI structures.

## Risks
Because the header is just an include wrapper, risk is mostly include-order or ABI drift in the UAPI header. Removing address includes could break code relying on this wrapper for complete type visibility.

## Test/Build Signals
Build coverage of L2TP PPP socket code is the primary signal. Runtime PPPoL2TP tunnel setup and socket option tests validate the included ABI definitions indirectly.
