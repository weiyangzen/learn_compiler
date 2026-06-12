# Research: sources/linux/drivers/phy/realtek/phy-rtk-usb3.c

## Purpose
This file implements the Realtek RTD USB3 PHY driver. It programs MDIO-accessed USB3 PHY registers, applies optional efuse and DT amplitude tuning, performs calibration toggles, optionally checks RX front-end offset, and exposes debugfs parameter reporting.

## Important APIs/Data Structures
- `struct phy_reg` stores the MDIO control register pointer.
- `struct phy_data` stores 8-bit MDIO address and 16-bit data.
- `struct phy_cfg` stores the register table and behavior flags such as efuse checking, toggle mode, one-shot toggling, default-parameter use, and RX offset checking.
- `struct phy_parameter` stores per-port MDIO register pointer plus efuse and DT amplitude values.
- `struct rtk_phy` stores device, mutable config copy, number of PHYs, parameters, and debugfs directory.
- PHY ops are `rtk_phy_init`, `rtk_phy_exit`, `rtk_phy_connect`, and `rtk_phy_disconnect`.

## Control Flow
Probe copies match config, sets `num_phy` to one, parses the MDIO resource and DT/nvmem tuning, creates a generic PHY, registers the provider, and creates debugfs files. Remove deletes debugfs state.

MDIO reads/writes poll `USB_MDIO_CTRL_PHY_BUSY`. Init writes all configured MDIO parameters unless default parameters are requested, then toggles force calibration. One-shot toggle mode enables debug registers, waits for a completion bit in register `0x30`, restores debug registers, and disables future toggles. RX offset checking may adjust register `0x0b` and restart initialization. Connect/disconnect callbacks rerun the toggle when enabled.

## Dependencies
- Linux platform, OF address, generic PHY, USB debug root, debugfs, nvmem, and polling APIs.
- Compatible match data includes RTD1295, RTD1319, RTD1319D, RTD1619, and RTD1619B USB3 PHYs.
- Optional nvmem cell: `usb_u3_tx_lfps_swing_trim`.
- Optional DT properties: `realtek,amplitude-control-coarse-tuning` and `realtek,amplitude-control-fine-tuning`.

## Integration Points
- USB3 controller consumers call generic PHY init and connect/disconnect hooks.
- debugfs exposes programmed and live MDIO register values.
- NVMEM and DT amplitude tuning mutate the register table before hardware programming.

## Risks
- The visible source contains duplicated braces and a duplicated `rx_offset_range` read; compile and logic review are needed.
- `of_iomap()` is used without validation and without unmap in remove.
- Port bounds check uses `index > num_phy`, allowing `index == num_phy` out-of-bounds.
- One-shot toggle modifies `phy_cfg->do_toggle`, shared across the whole driver state.
- `rtk_phy3_wait_vbusy()` return values are ignored by read/write after issuing commands, so timeout propagation is incomplete.

## Test/Build Signals
- Build signal: compile this file to catch syntax anomalies.
- Probe signal: match data and MDIO MMIO mapping must be valid.
- Init signal: MDIO busy polling should complete for all configured register writes and calibration toggles.
- Runtime signal: USB3 link should train reliably, and one-shot toggle completion should set bit 15 of register `0x30`.
- Debug signal: debugfs should report effective parameter values and live MDIO reads.
