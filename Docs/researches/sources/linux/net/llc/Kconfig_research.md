# Research: sources/linux/net/llc/Kconfig

## Purpose
This Kconfig file defines the Logical Link Control core and the user-visible LLC type 2 socket support option.

## Important APIs/data structures
`LLC` is a tristate core symbol without prompt. `LLC2` is a tristate prompt named "ANSI/IEEE 802.2 LLC type 2 Support" and selects `LLC`.

## Control flow
Selecting LLC2 enables connection-oriented LLC type 2 support and ensures the LLC core is built. The core symbol may also be selected by other networking features needing LLC infrastructure.

## Dependencies
No explicit dependencies are declared here. The implementation depends on networking core, socket, skb, netdevice, procfs/sysctl optionally, and 802.2 LLC protocol helpers.

## Integration points
The symbols are consumed by `net/llc/Makefile` to build `llc.o` for core LLC and `llc2.o` for PF_LLC/LLC2 socket support.

## Risks
Because `LLC` has no prompt, users generally reach it through selectors like `LLC2`; incorrect select relationships can omit core objects. Changing LLC2 from tristate would affect modular PF_LLC users.

## Test/build signals
Build coverage should include `LLC2=y`, `LLC2=m`, and disabled LLC2. Expected results are core LLC being selected and PF_LLC socket support being available only when LLC2 is enabled.
