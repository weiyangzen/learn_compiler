# Research: sources/linux/drivers/soc/ti/Makefile

## Purpose

This Makefile maps TI SoC driver Kconfig symbols to the object files built under `drivers/soc/ti`. It is the build integration point for Keystone Navigator, AMx3 power management, Wakeup-M3 IPC, TI SCI INTA MSI, K3 ring accelerator and SoC info, PRUSS, and OMAP SmartReflex.

## Important APIs/data structures

- `obj-$(CONFIG_KEYSTONE_NAVIGATOR_QMSS) += knav_qmss.o` with `knav_qmss-y := knav_qmss_queue.o knav_qmss_acc.o`: builds a composite QMSS object from queue and accumulator sources.
- `obj-$(CONFIG_KEYSTONE_NAVIGATOR_DMA) += knav_dma.o`: Keystone packet DMA.
- `obj-$(CONFIG_AMX3_PM) += pm33xx.o`: AMx3 power management.
- `obj-$(CONFIG_WKUP_M3_IPC) += wkup_m3_ipc.o`: Wakeup-M3 IPC.
- `obj-$(CONFIG_TI_SCI_INTA_MSI_DOMAIN) += ti_sci_inta_msi.o`: TI SCI interrupt aggregator MSI domain helper.
- `obj-$(CONFIG_TI_K3_RINGACC) += k3-ringacc.o`, `obj-$(CONFIG_TI_K3_SOCINFO) += k3-socinfo.o`, `obj-$(CONFIG_TI_PRUSS) += pruss.o`, and `obj-$(CONFIG_POWER_AVS_OMAP) += smartreflex.o`.

## Control flow

Kbuild evaluates each `obj-$(CONFIG_...)` line after configuration. Symbols set to built-in produce built-in objects, module-capable symbols set to module produce loadable modules where supported, and disabled symbols omit the object. The QMSS target is a composite object whose component list is provided by `knav_qmss-y`.

## Dependencies

The Makefile depends on Kconfig symbols defined in `drivers/soc/ti/Kconfig` and elsewhere, especially `CONFIG_POWER_AVS_OMAP` for SmartReflex. It assumes the named source files exist in the same directory and that Kbuild's composite object syntax is available.

## Integration points

This file is included by the parent `drivers/soc` build when TI SoC support objects are considered. It connects user-visible or selected Kconfig choices to actual driver compilation. The composite `knav_qmss.o` integrates multiple Keystone QMSS implementation files behind one config symbol.

## Risks

If a Kconfig symbol is renamed without updating this Makefile, the driver silently stops building. Composite object member lists must stay synchronized with source file names. `smartreflex.o` is controlled by a symbol not defined in the adjacent Kconfig file, so cross-directory Kconfig changes can affect this Makefile.

## Test/build signals

Build validation should enable each referenced config symbol and confirm the corresponding object appears in the build. Keystone QMSS should produce a composite object containing both queue and accumulator implementations. `make olddefconfig` and targeted `M=drivers/soc/ti` builds are useful smoke tests when changing these mappings.
