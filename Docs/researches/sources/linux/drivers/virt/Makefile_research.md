# Research: sources/linux/drivers/virt/Makefile

## Purpose
This Makefile maps virtualization-related Kconfig symbols to driver objects and subdirectories.

## Important APIs/Data Structures
Object selections include `fsl_hypervisor.o` for `CONFIG_FSL_HV_MANAGER`, `vmgenid.o` for `CONFIG_VMGENID`, unconditional `vboxguest/` and `coco/` directory traversal, `nitro_enclaves/` for `CONFIG_NITRO_ENCLAVES`, and `acrn/` for `CONFIG_ACRN_HSM`.

## Control Flow
kbuild evaluates each `obj-*` assignment based on configuration. Unconditional `obj-y` directories are visited whenever this Makefile is included; conditional directories are visited only when their config symbol is enabled.

## Dependencies
The file depends on Kconfig symbols defined in this directory and sourced subdirectories. The ACRN entry depends on `CONFIG_ACRN_HSM`.

## Integration Points
It connects `drivers/virt/Kconfig` selections to compilation of the corresponding source trees. In this source group, it is the parent build hook for `drivers/virt/acrn/Makefile`.

## Risks
Unconditional subdirectory traversal can still require subdirectory Makefiles to correctly gate their own objects. Misaligned Kconfig/Makefile symbols would silently omit or include driver code.

## Test/Build Signals
Build validation is visible from `make V=1` or kbuild logs showing selected objects/directories for different virtualization driver configs.
