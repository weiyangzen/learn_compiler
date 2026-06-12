# Research: sources/linux/drivers/soc/ti/Kconfig

## Purpose

This Kconfig file defines configuration entries for Texas Instruments SoC support drivers under `drivers/soc/ti`. It gates Keystone packet acceleration, AMx3 power management, Wakeup-M3 IPC, K3 ring accelerator and SoC info, PRU subsystem support, and the TI SCI interrupt aggregator MSI domain helper.

## Important APIs/data structures

- `menuconfig SOC_TI`: top-level boolean enabling visibility of most TI SoC driver options.
- `CONFIG_KEYSTONE_NAVIGATOR_QMSS`: Keystone Queue Manager Sub System driver option.
- `CONFIG_KEYSTONE_NAVIGATOR_DMA`: Keystone Navigator Packet DMA driver option.
- `CONFIG_AMX3_PM`: AM335x/AM437x power-management support with dependencies on Wakeup-M3 IPC, EMIF SRAM, SRAM, and OMAP RTC.
- `CONFIG_WKUP_M3_IPC`: IPC driver for communicating with the AMx3 Wakeup M3 firmware.
- `CONFIG_TI_K3_RINGACC`: K3 Ring Accelerator driver option depending on K3 or compile-test and TI SCI INTA IRQ chip.
- `CONFIG_TI_K3_SOCINFO`: K3 SoC information driver selecting `SOC_BUS` and `MFD_SYSCON`.
- `CONFIG_TI_PRUSS`: PRU-ICSS subsystem platform support.
- `CONFIG_TI_SCI_INTA_MSI_DOMAIN`: hidden bool selecting `GENERIC_MSI_IRQ`.

## Control flow

When `SOC_TI` is enabled, the visible options inside its block become selectable if their architecture and subsystem dependencies are met. Each option controls corresponding objects in the local Makefile. The hidden `TI_SCI_INTA_MSI_DOMAIN` option remains outside the menu block so other drivers can select it independently when MSI domain support is needed.

## Dependencies

The entries depend on architecture symbols such as `ARCH_KEYSTONE`, `ARCH_K3`, `SOC_AM33XX`, `SOC_AM43XX`, `SOC_DRA7XX`, subsystem symbols such as `WKUP_M3_RPROC`, `OMAP2PLUS_MBOX`, `TI_SCI_INTA_IRQCHIP`, `TI_EMIF_SRAM`, `SRAM`, `RTC_DRV_OMAP`, and common framework symbols selected by options.

## Integration points

The local `Makefile` maps these Kconfig symbols to TI SoC driver objects. Architecture platform configs enable these options to include TI SoC support. `COMPILE_TEST` broadens build coverage for K3 SoC info, ring accelerator, and PRUSS on non-target architectures.

## Risks

Dependency chains can hide required options; for example AMx3 PM needs several supporting drivers before it can be selected. The help text for `KEYSTONE_NAVIGATOR_DMA` contains a typo, but it does not affect configuration behavior. `TI_SCI_INTA_MSI_DOMAIN` is hidden and must be selected by dependent code, not manually enabled by users.

## Test/build signals

Configuration tests should verify that enabling each symbol builds the matching Makefile object and pulls required dependencies. `COMPILE_TEST` builds for K3 and PRUSS options are useful for catching generic build regressions. Platform defconfigs for Keystone, AMx3, and K3 should expose the expected menu entries under TI SoC support.
