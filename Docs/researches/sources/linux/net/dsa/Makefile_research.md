# Research: sources/linux/net/dsa/Makefile

## Purpose
This Makefile builds the DSA core, stubs, tag drivers, and trace include path.

## Important APIs and Data Structures
`obj-$(CONFIG_NET_DSA) += dsa_core.o` builds the composite DSA core from `conduit.o`, `devlink.o`, `dsa.o`, `netlink.o`, `port.o`, `switch.o`, `tag.o`, `tag_8021q.o`, `trace.o`, and `user.o`. When `CONFIG_NET_DSA` is set, `stubs.o` is built into `obj-y` so built-in networking code can access DSA stubs even if DSA is modular.

Tag driver object rules map each `CONFIG_NET_DSA_TAG_*` symbol to its implementation object. `CFLAGS_trace.o := -I$(src)` lets the tracing framework find `trace.h`.

## Control Flow
Kbuild links the composite core only when DSA is enabled, then independently builds selected tagger modules or built-in objects. The stubs rule is conditional but uses `obj-y` to preserve availability for core network code.

## Dependencies
This file depends on symbols declared in `Kconfig` and on local DSA source files. The trace object depends on local include path handling for generated trace code.

## Integration Points
The build composition mirrors the DSA architecture: core lifecycle, switch notifications, port operations, conduit handling, devlink, netlink, tag registry, tag_8021q helpers, tracing, and user netdev handling are linked into one DSA core.

## Risks
Forgetting to add a new core file to `dsa_core-y` leaves code unbuilt. Misplacing stubs into the module instead of built-in space would break built-in callers when DSA is a module. Missing tagger object rules prevent module autoload from satisfying protocol requests.

## Test and Build Signals
Build signals include `dsa_core.o`, `stubs.o`, and the selected `tag_*.o` objects appearing under matching Kconfig settings. Trace builds should succeed with `trace.h` found through the local include flag.
