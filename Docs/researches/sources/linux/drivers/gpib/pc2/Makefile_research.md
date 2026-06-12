# Research: sources/linux/drivers/gpib/pc2/Makefile

## Purpose
This Makefile connects the PC2/PC2a GPIB driver source to the kernel build system. When `CONFIG_GPIB_PC2` is enabled, it builds `pc2_gpib.o`.

## Important APIs/data structures
- `obj-$(CONFIG_GPIB_PC2) += pc2_gpib.o` maps the Kconfig symbol to the object produced from `pc2_gpib.c`.

## Control flow
Kbuild evaluates `CONFIG_GPIB_PC2`; if it is built-in or modular, the PC2 driver object is included according to the surrounding GPIB make hierarchy.

## Dependencies
- Depends on the external Kconfig symbol `CONFIG_GPIB_PC2`.
- Depends on `pc2_gpib.c` and the surrounding kernel GPIB build tree for include paths and module linkage.

## Integration points
- This is the build integration point for the PC2 driver implementation.
- The resulting object contains module init/exit registration for multiple `gpib_interface` names.

## Risks
- No composite object list is used; adding helper sources would require changing this file.
- If the Kconfig symbol is renamed or missing, the PC2 driver silently stops building.

## Test/build signals
- A build with `CONFIG_GPIB_PC2=y` or `m` should compile `pc2_gpib.c` as `pc2_gpib.o`.
- Build failures here are likely to surface from the C file or missing GPIB/NEC7210 headers.
