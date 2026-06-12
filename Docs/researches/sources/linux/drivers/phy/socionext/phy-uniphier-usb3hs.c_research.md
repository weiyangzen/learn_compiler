# Research: sources/linux/drivers/phy/socionext/phy-uniphier-usb3hs.c

## Purpose
This file implements the high-speed USB2-compatible PHY side of UniPhier USB3 controllers. It handles parent link/GIO resources, PHY clocks/resets, optional VBUS, fixed parameter writes, and optional NVMEM trim values.

## Important APIs/Data Structures
`struct uniphier_u3hsphy_priv` owns device state, MMIO, clocks, resets, VBUS, and SoC data. `struct uniphier_u3hsphy_soc_data` describes legacy mode, parameter count, indirect parameter table, base config registers, and optional trim function. `struct uniphier_u3hsphy_trim_param` carries `rterm`, `sel_t`, and `hs_i` values read from NVMEM.

## Control Flow
Probe acquires non-legacy PHY resources or legacy GIO resources, plus common link clock/reset and optional VBUS. Init enables parent resources; non-legacy paths copy base config values, update them from NVMEM if valid, write `HSPHY_CFG0/1`, and apply indirect parameter fields. Power-on enables external/PHY clocks, deasserts PHY reset, and enables VBUS. Exit and power-off unwind.

## Dependencies
The driver depends on clk, reset, regulator, NVMEM consumer, platform MMIO, generic PHY, and bitfield helpers.

## Integration Points
The OF match table selects Pro5 legacy data, PXs2 data, LD20 trim-capable data, PXs3 data, or NX1 using PXs3 values. It is built together with the SS PHY under `CONFIG_PHY_UNIPHIER_USB3`.

## Risks
NVMEM all-zero trim values are deliberately ignored, so factory data absence falls back to defaults without failing. The init error path asserts `rst_parent` but not `rst_parent_gio` after some failures, which should be reviewed against expected reset topology. Incorrect legacy flag selection changes required clock/reset names.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_UNIPHIER_USB3`. Runtime signals include no deferred NVMEM failures, successful parent/PHY clock sequencing, valid USB2 high-speed operation through a USB3 controller, and clean VBUS toggling.
