# Research: sources/linux/fs/lockd/Makefile

## Purpose
This Makefile defines how the kernel Network Lock Manager implementation is built. It selects the base lockd object list, optional NLMv4 and procfs components, trace include flags, and developer rules for regenerating checked-in xdrgen outputs.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_LOCKD)`, `lockd-y`, `lockd-$(CONFIG_LOCKD_V4)`, and `lockd-$(CONFIG_PROC_FS)`. `ccflags-y += -I$(src)` makes local headers visible for trace events. The `xdrgen` phony target names generated definitions, declarations, and source files for NLMv4 XDR.

## Control Flow
When `CONFIG_LOCKD` is enabled, Kbuild links `lockd.o` from client, server, host, monitor, trace, XDR, and netlink objects. `CONFIG_LOCKD_V4` adds NLMv4 client/server procedure and generated XDR files. `CONFIG_PROC_FS` adds `procfs.o`. The `xdrgen` rules run the sunrpc xdrgen tool against `Documentation/sunrpc/xdr/nlm4.x` only when developers explicitly request regeneration.

## Dependencies
The build depends on kernel Kbuild conditionals, local lockd headers, generated trace headers, the SUNRPC xdrgen tool, and the checked-in generated files `nlm4xdr_gen.c` and `nlm4xdr_gen.h`.

## Integration Points
The object list integrates all lockd client/server code into the `lockd` module or built-in object selected by `CONFIG_LOCKD`. Optional NLMv4 files match declarations in `lockd.h` and `nlm4xdr_gen.h`. Procfs integration is gated separately so non-proc builds retain stubs.

## Risks
Forgetting to update generated XDR files after changing the XDR specification can leave source and protocol definitions inconsistent. Removing `-I$(src)` can break trace event includes. Conditional object mismatches can create unresolved symbols, especially around `CONFIG_LOCKD_V4` references to `nlm_version4` or server v4 procedures.

## Test/Build Signals
Build signals include successful `CONFIG_LOCKD=y/m` builds, both with and without `CONFIG_LOCKD_V4` and `CONFIG_PROC_FS`. The `make xdrgen` path should reproduce checked-in generated files after xdr spec changes without being required for ordinary builds.
