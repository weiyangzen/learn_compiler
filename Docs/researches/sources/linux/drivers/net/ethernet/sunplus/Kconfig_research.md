# Research: sources/linux/drivers/net/ethernet/sunplus/Kconfig

## Purpose
This Kconfig file adds the Sunplus Ethernet vendor menu and the Sunplus SP7021 dual 10M/100M Ethernet driver option.

## Important APIs/Data Structures
The file defines `NET_VENDOR_SUNPLUS` as a boolean vendor gate and `SP7021_EMAC` as a tristate driver symbol. `NET_VENDOR_SUNPLUS` defaults to yes when `ARCH_SUNPLUS` or `COMPILE_TEST` is available. `SP7021_EMAC` depends on `SOC_SP7021` or `COMPILE_TEST` and selects `PHYLIB`.

## Control Flow
Kconfig first exposes the vendor gate. If `NET_VENDOR_SUNPLUS` is enabled, it exposes `SP7021_EMAC`. Selecting the driver as built-in or module controls whether the Makefile builds the SP7021 EMAC object group.

## Dependencies
The vendor menu depends on `ARCH_SUNPLUS || COMPILE_TEST`. The concrete driver depends on `SOC_SP7021 || COMPILE_TEST` and selects the kernel PHY library. No source files are included directly here; this is configuration metadata.

## Integration Points
The symbol `CONFIG_SP7021_EMAC` is consumed by `sources/linux/drivers/net/ethernet/sunplus/Makefile`, which builds `sp7021_emac.o` from several implementation objects. The vendor gate integrates with the broader Ethernet vendor Kconfig hierarchy.

## Risks
`COMPILE_TEST` allows building the driver outside native Sunplus SoC configurations, so implementation files must tolerate missing runtime hardware. Selecting `PHYLIB` couples the driver to phylib availability and behavior. Disabling the vendor gate hides the concrete driver regardless of SoC support.

## Test/Build Signals
Build signals are Kconfig visibility of `NET_VENDOR_SUNPLUS`, successful `SP7021_EMAC=y` and `SP7021_EMAC=m` configurations, and confirmation that `PHYLIB` is selected. COMPILE_TEST builds should catch missing includes or architecture assumptions.
