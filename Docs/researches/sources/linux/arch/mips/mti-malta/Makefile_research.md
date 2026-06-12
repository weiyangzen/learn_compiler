# Research: sources/linux/arch/mips/mti-malta/Makefile

## Purpose
Defines the Malta platform object list and a compile flag needed for device-tree shim code.

## Important APIs/data structures
- `obj-y` includes `malta-dtshim.o`, `malta-init.o`, `malta-int.o`, `malta-memory.o`, `malta-platform.o`, `malta-setup.o`, and `malta-time.o`.
- `CFLAGS_malta-dtshim.o = -I$(src)/../../../scripts/dtc/libfdt` injects local libfdt headers for the shim.

## Control flow
When the Malta platform directory is selected, the build system always compiles and links the listed objects. The DT shim receives an extra include path so it can use libfdt internals during kernel-side DT rewriting.

## Dependencies
Depends on the parent MIPS build system for directory inclusion and on libfdt headers under the kernel scripts tree.

## Integration points
This makefile is the aggregation point for all Malta platform support in the listed subset. It also exposes that `malta-dtshim.c` is special enough to need direct libfdt include wiring.

## Risks
Missing or stale object lists would silently drop platform functionality. The custom CFLAGS line couples the source to an internal scripts-tree header layout.

## Test/build signals
The explicit object list is the main build signal. Successful Malta builds must compile all seven objects and resolve libfdt includes for the shim.
