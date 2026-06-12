# Research: sources/linux/drivers/ntb/hw/amd/Makefile

## Purpose
This Makefile builds the AMD NTB hardware driver object when enabled.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_NTB_AMD) += ntb_hw_amd.o`.

## Control Flow
Kbuild compiles and links `ntb_hw_amd.o` into the kernel or as a module according to `CONFIG_NTB_AMD`.

## Dependencies
It depends on `CONFIG_NTB_AMD` from the local Kconfig and on the parent hardware Makefile entering the `amd/` directory.

## Integration Points
It maps the AMD Kconfig option to the implementation in `ntb_hw_amd.c` and its private header `ntb_hw_amd.h`.

## Risks
No additional objects are listed, so all AMD NTB code must remain in `ntb_hw_amd.c` or be pulled through normal compilation includes.

## Test/Build Signals
With `CONFIG_NTB_AMD=m/y`, Kbuild should produce `ntb_hw_amd.o` without unresolved symbols against the NTB core and PCI APIs.
