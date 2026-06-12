# Research: sources/linux/arch/arm/probes/uprobes/Makefile

## Purpose
This make fragment wires the ARM uprobe backend into the kernel build when `CONFIG_UPROBES` is enabled. It is the narrow build entry point for architecture-specific ARM user-space probe support.

## Important APIs/data structures
- `obj-$(CONFIG_UPROBES) += core.o actions-arm.o`: kbuild selector that adds the two ARM uprobe implementation objects.

## Control flow
Build-time only. When `CONFIG_UPROBES=y` or `m`, kbuild descends into this directory and compiles `core.c` and `actions-arm.c`; otherwise this directory contributes no objects.

## Dependencies
- Depends on kbuild variable expansion and the `CONFIG_UPROBES` configuration symbol.
- Pulls in the functionality implemented in `core.c` and `actions-arm.c`.

## Integration points
- Integrates with the generic ARM probe decoder via the compiled source files.
- Serves as the architectural counterpart to generic uprobes infrastructure under `linux/uprobes`.

## Risks
- Minimal logic here, but a wrong object list would silently drop architecture support or break linking for ARM uprobes.

## Test/build signals
- Positive signal is a successful build of `core.o` and `actions-arm.o` when `CONFIG_UPROBES` is enabled.
- A disabled `CONFIG_UPROBES` should exclude this backend entirely.
