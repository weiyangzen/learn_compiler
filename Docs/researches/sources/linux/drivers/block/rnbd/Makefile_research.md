# Research: sources/linux/drivers/block/rnbd/Makefile

## Purpose
Defines how the RNBD block-driver components are compiled and linked, including a local include-path override for RTRS headers and the object composition for separate client and server modules.

## Important APIs/Data Structures
- `ccflags-y := -I$(srctree)/drivers/infiniband/ulp/rtrs`: adds the RTRS source directory to the compiler include path for this subtree.
- `rnbd-client-y`: aggregates `rnbd-clt.o` and `rnbd-clt-sysfs.o` into the client module.
- `CFLAGS_rnbd-srv-trace.o = -I$(src)`: adds a per-object include path so the server trace compilation can find local generated or local-only headers.
- `rnbd-server-y`: aggregates `rnbd-srv.o`, `rnbd-srv-sysfs.o`, and `rnbd-srv-trace.o`.
- `obj-$(CONFIG_BLK_DEV_RNBD_CLIENT)` and `obj-$(CONFIG_BLK_DEV_RNBD_SERVER)`: gate final module emission on Kconfig symbols.

## Control Flow
There is no runtime control flow. Kbuild reads this file after Kconfig resolution, applies the subtree-wide and per-object compiler flags, builds the listed object groups, and emits `rnbd-client.o` and `rnbd-server.o` only when the corresponding configuration options are enabled.

## Dependencies
- Linux Kbuild variable conventions.
- Kconfig symbols from the local `Kconfig`.
- RTRS headers located under `drivers/infiniband/ulp/rtrs`.
- Local RNBD translation units referenced by the object lists.

## Integration Points
- Bridges configuration to actual build outputs: if the Kconfig client/server symbols are enabled, this file decides which translation units become part of each resulting module.
- The explicit RTRS include path shows that RNBD consumes transport internals or non-exported headers from the RTRS subtree rather than relying only on public include directories.
- The trace-object flag indicates the server-side trace build has a tighter coupling to its local source directory than the rest of the files.

## Risks
- The extra `ccflags-y` dependency on the RTRS source tree is fragile with respect to directory moves or include-layout refactors.
- Client and server object lists are hand-maintained; forgetting to add a new source file here yields link-time or missing-feature failures rather than obvious source-level errors.
- Per-object include flags for tracing are easy to overlook during refactors, which can break builds only for specific configs that enable the server path.

## Test/Build Signals
- The primary signal is successful Kbuild linkage of `rnbd-client` and `rnbd-server` under the expected configs.
- `make M=drivers/block/rnbd` or wider kernel builds should fail quickly if object lists or include paths drift.
- Config-matrix builds that toggle client-only, server-only, and both-enabled combinations are the most relevant validation for this file.
