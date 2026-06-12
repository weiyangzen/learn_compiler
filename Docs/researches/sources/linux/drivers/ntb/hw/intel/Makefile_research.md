# Research: sources/linux/drivers/ntb/hw/intel/Makefile

## Purpose
This Makefile wires the Intel NTB hardware driver into the kernel build. It defines the module target controlled by `CONFIG_NTB_INTEL` and lists the generation-specific source objects that form the module.

## Important APIs/Data Structures
`obj-$(CONFIG_NTB_INTEL) += ntb_hw_intel.o` declares the final built-in or module object. `ntb_hw_intel-y := ntb_hw_gen1.o ntb_hw_gen3.o ntb_hw_gen4.o` declares the composite object members.

## Control Flow
When `CONFIG_NTB_INTEL` is enabled, Kbuild compiles the three generation files and links them into `ntb_hw_intel.o`. Gen1 provides the module metadata, module init/exit, PCI ID table, shared code, and dispatch into Gen3/Gen4, so no separate `ntb_hw_intel.c` source is required.

## Dependencies
The Makefile depends on the Kconfig symbol from `Kconfig` and on the presence of `ntb_hw_gen1.c`, `ntb_hw_gen3.c`, and `ntb_hw_gen4.c`. Header dependencies are handled by the source files.

## Integration Points
This file is consumed by the parent NTB hardware build. The composite module name must match the module metadata and PCI driver name expectations from `ntb_hw_gen1.c`, where `NTB_NAME` is `ntb_hw_intel`.

## Risks
Because module init and PCI registration live in `ntb_hw_gen1.c`, removing that object or reordering into separate targets would break the module. Adding future generation support requires adding a new object here and then updating common PCI ID dispatch logic.

## Test/Build Signals
With `CONFIG_NTB_INTEL=m`, the expected output is a single `ntb_hw_intel.ko`. With `CONFIG_NTB_INTEL=y`, the three object files are linked into the built-in kernel image through the composite target.
