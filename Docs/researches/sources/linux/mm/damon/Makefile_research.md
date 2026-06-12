# Research: sources/linux/mm/damon/Makefile

## Purpose

`Makefile` maps DAMON Kconfig symbols to the objects compiled into the kernel under `mm/damon`.

## Important APIs/Data Structures

- `obj-y := core.o` always builds the DAMON core when this directory is included.
- `CONFIG_DAMON_VADDR` adds `ops-common.o` and `vaddr.o`.
- `CONFIG_DAMON_PADDR` adds `ops-common.o` and `paddr.o`.
- `CONFIG_DAMON_SYSFS` adds `sysfs-common.o`, `sysfs-schemes.o`, and `sysfs.o`.
- `CONFIG_DAMON_RECLAIM`, `CONFIG_DAMON_LRU_SORT`, and `CONFIG_DAMON_STAT` each add `modules-common.o` plus the corresponding module object.

## Control Flow

Kbuild evaluates the `obj-*` assignments after Kconfig resolution. Core is built unconditionally for the DAMON directory, while every backend, interface, and module object is conditional on its config symbol. `ops-common.o` can be requested by both virtual and physical address backends; Kbuild de-duplicates repeated object names for the built-in object list.

## Dependencies

This file depends on Kbuild semantics and the symbols defined by `sources/linux/mm/damon/Kconfig`. It assumes the referenced source files exist in the same directory.

## Integration Points

The file is the build link between DAMON configuration and implementation. It ensures shared helpers are compiled only when consumers are enabled: `ops-common.o` for address backends and `modules-common.o` for policy modules.

## Risks

Because `core.o` is unconditional within the directory, higher-level Makefiles must include `mm/damon/` only when DAMON is intended to build. Shared object duplication must remain compatible with Kbuild behavior. Adding a new backend or module without updating this file would leave its source unreachable.

## Test/Build Signals

Build signals are the presence or absence of object files in Kbuild output for each `CONFIG_DAMON_*` combination. Useful checks include enabling both `DAMON_VADDR` and `DAMON_PADDR` to ensure `ops-common.o` links once, enabling each module separately, and building with `DAMON_SYSFS` disabled to verify sysfs objects are omitted.
