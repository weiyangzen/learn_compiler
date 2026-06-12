# Research: sources/linux/drivers/phy/intel/phy-intel-keembay-usb.c

## Purpose
This driver initializes the Intel Keem Bay USB PHY and USB subsystem clocks/resets. It maps CPR and slave APB register blocks, powers analog blocks, selects reference clock source, runs SRAM initialization handshakes, and releases the DWC3 core reset.

## Important APIs/Data Structures
`struct keembay_usb_phy` stores device plus CPR and slave APB regmaps. `keembay_usb_phy_ops` implements `.init`. Helpers `keembay_usb_clocks_on()`, `keembay_usb_core_off()`, `keembay_usb_core_on()`, and `keembay_usb_phys_on()` wrap register sequences for clock/reset/IDDQ/core control.

## Control Flow
Probe maps `cpr-apb-base` and `slv-apb-base` resources into regmaps, creates the Generic PHY, registers a provider, enables subsystem clocks and resets, powers analog blocks out of IDDQ, selects pad reference clock, and turns on the DWC3 core before the DWC3 driver initializes. PHY init holds core reset, waits after clock enable, releases PHY POR/reset, toggles the USB3 parallel CR clock/select bits, polls `PHY0_SRAM_INIT_DONE`, sets `PHY0_SRAM_EXT_LD_DONE`, waits, and releases core reset.

## Dependencies
The driver depends on Generic PHY, regmap MMIO, platform named resources, bitfield helpers, and delay/polling APIs. It is selected by `PHY_INTEL_KEEMBAY_USB` and uses compatible string `intel,keembay-usb-phy`.

## Integration Points
The DWC3 controller consumes this PHY through a simple provider. The probe-time core-on step is explicitly ordered to prepare the core before DWC3 driver initialization.

## Risks
The driver has no explicit power-off or exit callback, so clocks and core state are established at probe and left enabled. Probe does hardware side effects after provider registration; a later clock setup failure returns probe failure but the PHY provider was already created by devm. SRAM polling timeout is the main readiness signal; failures leave the core held/reset depending on sequence point.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_INTEL_KEEMBAY_USB`. Runtime signals include successful named resource mapping, clock/reset set writes, SRAM init completion within 10 ms, and DWC3 probe/enumeration after PHY init.
