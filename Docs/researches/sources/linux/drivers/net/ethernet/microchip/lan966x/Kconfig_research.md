# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/Kconfig

## Purpose
This Kconfig fragment defines build options for the Microchip LAN966x switch driver and its optional Data Center Bridging support.

## Important APIs/Data Structures
`CONFIG_LAN966X_SWITCH` is a tristate option for the switch driver. It depends on optional PTP clock support, MMIO, OF, switchdev, and compatible bridge configuration, and selects PHYLINK, PAGE_POOL, VCAP, and FDMA. `CONFIG_LAN966X_DCB` is a bool subfeature depending on LAN966x plus DCB and defaults to enabled.

## Control Flow
Selecting `LAN966X_SWITCH` enables compilation of the composite `lan966x-switch` object in the Makefile. Selecting `LAN966X_DCB` adds `lan966x_dcb.o` to that composite object and enables the DCB initialization path through the conditional prototypes in `lan966x_main.h`.

## Dependencies
The driver is tied to the platform/OF model, switchdev bridge offload, PHYLINK, page-pool RX buffering, VCAP classification, FDMA support, and optional PTP. DCB support additionally requires the kernel DCB subsystem.

## Integration Points
This file feeds the LAN966x Makefile and controls whether `lan966x_dcb_init` is a real implementation or an inline no-op.

## Risks
The switch option selects several shared Microchip libraries; build breakage in VCAP or FDMA impacts LAN966x. Bridge dependency handling permits builds without bridge support but requires care for switchdev paths guarded by configuration.

## Test/Build Signals
Expected signals include successful builds for built-in and module configurations, correct inclusion/exclusion of `lan966x_dcb.o`, and generated module support for the platform driver named `lan966x-switch`.
