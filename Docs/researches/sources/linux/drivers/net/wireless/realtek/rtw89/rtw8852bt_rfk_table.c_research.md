# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.c

## Purpose

`rtw8852bt_rfk_table.c` defines the RTL8852BT TSSI/RFK register tables declared by `rtw8852bt_rfk_table.h`. The tables are static arrays of masked register writes wrapped by `RTW89_DECLARE_RFK_TBL`, allowing `rtw8852bt_rfk.c` to apply common, path-specific, band-specific, and alignment-specific TSSI setup through the RFK parser.

## Important APIs and Data Structures

- Each table is an array of `struct rtw89_reg5_def` entries built with `RTW89_DECL_RFK_WM(address, mask, value)`.
- `RTW89_DECLARE_RFK_TBL(name)` emits the external `struct rtw89_rfk_tbl` object consumed by RFK code.
- System tables: `rtw8852bt_tssi_sys_defs`, plus path A/B and 2G/5G variants.
- TX power tables: `rtw8852bt_tssi_init_txpwr_defs_a/b` and HE TB variants.
- Calibration support tables: `rtw8852bt_tssi_dck_defs_a/b`, `rtw8852bt_tssi_dac_gain_defs_a/b`, and slope tables for path A/B and 2G/5G.
- Alignment defaults: path A/B tables for 2G, 5G low, 5G middle, and 5G high groups.
- Final slope enable tables: `rtw8852bt_tssi_slope_defs_a/b`.

## Control Flow

This file has no branching runtime logic. Its effective flow is data-driven: compilation creates `rtw89_rfk_tbl` descriptors, then `rtw8852bt_rfk.c` selects a descriptor based on RF path and channel band and passes it to `rtw89_rfk_parser`. The parser applies each masked write in table order.

## Dependencies

The only direct include is `rtw8852bt_rfk_table.h`, which includes `phy.h` for RFK table and register-entry types/macros.

## Integration Points

- `_tssi_set_sys()` in `rtw8852bt_rfk.c` applies the common system table and a path/band-specific system table.
- TSSI TX power, HE TB, DCK, DAC gain, slope, and alignment helpers in `rtw8852bt_rfk.c` select these exported tables by path and channel group.
- The companion header exposes only the declared `struct rtw89_rfk_tbl` objects; raw arrays remain file-local.

## Risks

- Register-table data is opaque to the compiler beyond type shape. Wrong addresses, masks, or values will compile but can break RF calibration.
- Table ordering matters because later writes can depend on earlier register state.
- Path A and path B tables use parallel address ranges. Copy/paste drift between them can make one RF path behave differently.
- Band-group alignment tables encode fixed defaults for 2G and three 5G ranges; channel grouping logic in `rtw8852bt_rfk.c` must match these assumptions.
- A missing `RTW89_DECLARE_RFK_TBL` wrapper would leave a table unavailable to the header declaration and cause link failures.

## Test and Build Signals

- Build should validate every exported table named in `rtw8852bt_rfk_table.h`.
- RFK/TSSI runtime logs and stable TX power on both paths indicate the parser can consume these tables.
- Channel tests across 2G, 5G low, 5G middle, and 5G high ranges are important because each range selects different alignment data.
- A failure isolated to one RF path suggests comparing the corresponding A/B table pair first.
