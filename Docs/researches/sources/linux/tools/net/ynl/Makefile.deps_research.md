# Research: sources/linux/tools/net/ynl/Makefile.deps

## Purpose
`Makefile.deps` defines per-generated-family CFLAGS for YNL generated C objects so they can include kernel uAPI headers directly from the kernel source tree.

## Important APIs/Data Structures
`UAPI_PATH` points at `../../../../include/uapi/`. Helper macros `get_hdr_inc` and `get_hdr_inc2` create `-D` header-guard definitions plus `-include` directives. Variables named `CFLAGS_<family>` add family-specific uAPI headers.

## Control Flow
There are no targets. Including Makefiles expand the helper macros and assign CFLAGS for families such as `devlink`, `ethtool`, `netdev`, `nl80211`, `nfsd`, `rt-*`, `tc`, and `wireguard`.

## Dependencies
It depends on kernel uAPI header locations and guard names matching installed-header behavior. It is included by `generated/Makefile`.

## Integration Points
Generated object rules use `$(CFLAGS_$*)`, so each generated `%-user.o` can compile against the exact uAPI headers needed by that netlink family without copying all headers into `tools/include`.

## Risks
Header guard defines are manually maintained; mismatches can cause double definitions or missing declarations. Kernel header moves or renamed families require updates here.

## Test/Build Signals
The signal is successful compilation of generated `*-user.o` files for families with extra uAPI requirements, especially header-heavy families such as `ethtool` and `tc`.
