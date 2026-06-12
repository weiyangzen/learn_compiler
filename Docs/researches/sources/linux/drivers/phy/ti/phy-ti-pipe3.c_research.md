# Research: sources/linux/drivers/phy/ti/phy-ti-pipe3.c

## Purpose
This file implements the TI PIPE3 PHY driver for USB3, SATA, and PCIe PHY modes. It programs DPLL parameters, PHY RX analog/digital/equalizer settings, PHY power controls, PCIe PCS delay, clock resources, and SATA-specific errata handling.

## Important APIs and Data Structures
`struct ti_pipe3` is the driver context with PLL/RX/TX bases, control device, clocks, mode, syscon handles, register offsets, DPLL map, and per-mode settings. `struct pipe3_dpll_map` and `struct pipe3_dpll_params` map system-clock rates to PLL parameters for USB and SATA. `struct pipe3_settings` stores RX calibration fields for USBSS, SATA, and PCIe. Generic `phy_ops` implement init, exit, power_on, and power_off.

## Control Flow
Probe selects mode data from the compatible string, maps PLL and RX/TX resources as required, obtains syscon/control-module integration, gets clocks, enables runtime PM, keeps SATA refclk prepared for errata i783, creates the PHY/provider, and powers the PHY off. Init enables clocks, handles PCIe PCS programming, brings non-PCIe DPLL out of idle, avoids reprogramming locked SATA DPLL, programs the DPLL, and calibrates RX settings. Power-on writes clock frequency and TX/RX power commands through syscon or calls the control-module helper; PCIe also calibrates on power-on. Exit idles non-PCIe DPLL, waits for powerdown, toggles SATA PLL soft reset if available, and disables clocks.

## Dependencies
The driver depends on generic PHY, OMAP control PHY exports, syscon/regmap, common clocks, runtime PM, named platform resources, and OF match data. It uses direct MMIO for PLL and RX/TX programming and regmap for shared control registers.

## Integration Points
USB3, SATA, and PCIe controller drivers consume the generic PHY through the OF provider. Device-tree properties may provide `syscon-phy-power`, `syscon-pcs`, and `syscon-pllreset`; otherwise the driver falls back to `ctrl-module` for power/PCS operations. Clocks named `refclk`, `wkupclk`, `sysclk`, PCIe DPLL clocks, and dividers integrate with the common clock tree.

## Risks
Unsupported `sysclk` rates fail DPLL programming. SATA errata i783 intentionally keeps refclk enabled and can prevent expected power savings. PCIe path has no internal DPLL programming but has strict clock setup requirements. Some `regmap_update_bits()` calls in power paths do not check return values. Fallback between syscon and control-module APIs increases DT compatibility surface.

## Test and Build Signals
Build coverage requires TI PIPE3 support and OMAP control PHY symbols. Probe logs identify missing named resources, clocks, or syscon offsets. Runtime signals are DPLL lock within timeout, successful PCIe PCS delay programming, USB3/SATA/PCIe link training, clean DPLL idle on exit, and no regressions across old `ctrl-module` and newer syscon DT bindings.
