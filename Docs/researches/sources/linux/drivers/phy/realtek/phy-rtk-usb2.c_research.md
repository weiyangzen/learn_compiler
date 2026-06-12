# Research: sources/linux/drivers/phy/realtek/phy-rtk-usb2.c

## Purpose
This file implements the Realtek RTD USB2 PHY driver. It programs page-based USB2 PHY parameters, applies efuse and DT compensation for DC driving/disconnect levels, supports connect/disconnect toggling for sensitivity calibration, and exposes debugfs state.

## Important APIs/Data Structures
- `struct phy_reg` stores the wrapper VStatus register, GUSB2PHYACC register, and VStatus lane index.
- `struct phy_data` stores page register address/data pairs.
- `struct phy_cfg` is per-SoC configuration: page0/page1/page2 tables, number of PHYs, efuse behavior, masks, disconnect location, toggle behavior, and default-parameter flags.
- `struct phy_parameter` stores per-port MMIO handles plus efuse and DT-derived tuning values.
- `struct rtk_phy` is driver state with device, mutable config copy, number of PHYs, parameters, and debugfs directory.
- PHY ops are `rtk_phy_init`, `rtk_phy_exit`, `rtk_phy_connect`, and `rtk_phy_disconnect`.

## Control Flow
Probe obtains match config, copies it into mutable memory, sets `num_phy`, parses per-port MMIO/DT/nvmem data, creates a generic PHY, registers the provider, and creates debugfs files. Remove deletes debugfs entries.

PHY register access uses the GUSB2PHYACC/VStatus protocol with busy polling. Initialization iterates each port, writes configured page tables unless default parameters are requested, then performs toggle calibration. DT and efuse parsing update cached page data before init. Connect/disconnect callbacks retoggle sensitivity and driving/disconnect settings for a selected port.

## Dependencies
- Linux platform, OF address, generic PHY, USB common/debug root, debugfs, nvmem, sys_soc, syscon/regmap headers, and polling APIs.
- Compatible match data covers RTD1295, RTD1312C, RTD1315E, RTD1319, RTD1319D, RTD1395, RTD1395 two-port, RTD1619, and RTD1619B USB2 PHYs.
- Optional nvmem cells: `usb-dc-cal` and `usb-dc-dis`.
- Optional DT properties include `realtek,inverse-hstx-sync-clock`, `realtek,driving-level`, `realtek,driving-level-compensate`, and `realtek,disconnection-compensate`.

## Integration Points
- DWC3/USB controller consumers use generic PHY init and connect/disconnect callbacks.
- debugfs exposes effective config, page registers, and per-PHY tuning under the USB debug root.
- NVMEM and SoC-family detection adjust electrical tuning, including a special Realtek Groot workaround.

## Risks
- The visible source contains duplicated declarations and malformed-looking duplicated braces/function headers; it should be compile-checked.
- `of_iomap()` return values are used directly and offset by port index without NULL/error validation or unmap in remove.
- The port bounds check uses `index > num_phy`; `index == num_phy` is still out of bounds and would pass.
- The mutable `phy_cfg` page data is shared across ports, so per-port updates can affect later ports.
- Register access returns negative errors cast to `char` in reads, which can be confused with valid byte values.

## Test/Build Signals
- Build signal: compile this file to catch the visible syntax anomalies.
- Probe signal: both MMIO mappings must be valid, match data must exist, and PHY provider registration should succeed.
- Init signal: all configured page writes should complete without busy timeouts.
- Runtime signal: connect/disconnect should toggle calibration per port without out-of-bounds access.
- Debug signal: debugfs `parameter` should show expected page data and live register reads.
