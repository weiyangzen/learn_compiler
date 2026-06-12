# Research: sources/linux/net/xfrm/Kconfig

## Purpose
`Kconfig` defines the build-time feature switches for the Linux XFRM/IPsec subsystem. It selects the core transform framework, user configuration APIs, algorithm support, virtual XFRM interfaces, statistics, PF_KEY compatibility, IPComp, IP-TFS, and ESP-in-TCP availability.

## Important APIs/data structures
The file does not define C APIs, but it creates the configuration symbols consumed by the build and source code:
- `CONFIG_XFRM` enables the core framework and selects `GRO_CELLS` and `SKB_EXTENSIONS`.
- `CONFIG_XFRM_ALGO`, `CONFIG_XFRM_AH`, `CONFIG_XFRM_ESP`, and `CONFIG_XFRM_IPCOMP` select crypto dependencies.
- `CONFIG_XFRM_USER` and `CONFIG_XFRM_USER_COMPAT` gate netlink user-space control and 32-bit compat translation.
- `CONFIG_XFRM_INTERFACE` gates virtual XFRM netdevices.
- `CONFIG_XFRM_IPTFS` gates RFC 9347 IP-TFS/AGGFRAG mode.
- `CONFIG_XFRM_ESPINTCP` is a boolean symbol for ESP-in-TCP support.

## Control flow
Kconfig dependencies and selects determine which compilation units become reachable. `XFRM_USER` selects `XFRM_ALGO`, algorithm protocol symbols select required crypto primitives, and `XFRM_INTERFACE` requires IPv6 in addition to XFRM. Optional symbols such as sub-policy, migration, statistics, PF_KEY migration, IP-TFS, and compat support add targeted subsystem behavior.

## Dependencies
The root dependency is `INET`. Crypto-backed options depend on the kernel crypto API symbols they select. `XFRM_USER_COMPAT` additionally depends on compat ABI alignment support and efficient unaligned access. `XFRM_STATISTICS` depends on procfs, and `XFRM_INTERFACE` depends on IPv6.

## Integration points
These symbols are consumed by `sources/linux/net/xfrm/Makefile` and by conditional compilation throughout XFRM protocol, tunnel, interface, and offload code. User-facing integration is through kernel configuration menus and module/built-in selection.

## Risks
Incorrect dependency changes can expose code without required crypto, IPv6, procfs, compat, or skb extension support. Silent symbols such as `XFRM`, `XFRM_AH`, `XFRM_ESP`, and `XFRM_ESPINTCP` are often selected by other protocols, so changing them can break non-obvious builds.

## Test/build signals
Build coverage should include `XFRM=y`, `XFRM=m` through selectable dependents, `XFRM_USER_COMPAT`, `XFRM_INTERFACE`, `XFRM_IPCOMP`, and `XFRM_IPTFS`. Expected signals are object selection in the XFRM Makefile, successful crypto dependency resolution, and availability of the configured netlink, interface, compression, or IP-TFS functionality.
