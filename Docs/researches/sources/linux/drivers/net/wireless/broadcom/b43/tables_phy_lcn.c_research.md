# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_phy_lcn.c

## Purpose

`tables_phy_lcn.c` implements LCN-PHY table access and initialization for the b43 driver. It provides static LCN table payloads, a TX gain table format, RF power/PAPD table preparation, and low-level read/write helpers for LCN PHY hardware tables.

## Important APIs/Data Structures

- `struct b43_lcntab_tx_gain_tbl_entry` describes each TX gain entry with gain multipliers and component gains (`gm`, `pga`, `pad`, `dac`, `bb_mult`).
- Static arrays `b43_lcntab_0x00` through table-specific names such as `b43_lcntab_0x18` provide the base LCN table payloads.
- `b43_lcntab_tx_gain_tbl_2ghz_ext_pa_rev0` is the 128-entry external-PA 2 GHz TX gain table loaded when SPROM board flags indicate a FEM.
- Public accessors are `b43_lcntab_read`, `b43_lcntab_read_bulk`, `b43_lcntab_write`, and `b43_lcntab_write_bulk`.
- `b43_phy_lcn_tables_init` is the public LCN table initializer.

## Control Flow

The accessor functions mirror the other b43 table modules: decode width from the high bits of the offset, strip the type bits, program `B43_PHY_LCN_TABLE_ADDR`, and use `B43_PHY_LCN_TABLE_DATALO` plus `B43_PHY_LCN_TABLE_DATAHI` for 32-bit values. Bulk helpers rely on hardware table auto-increment while advancing a byte pointer through the caller buffer.

Initialization starts by uploading static tables through `b43_phy_lcn_upload_static_tables`. If the current band is 2 GHz and SPROM `B43_BFL_FEM` is present, it loads the external-PA TX gain table into table 7 offsets `0xc0+i` and updates DAC/baseband multiplier fields at `0x140+i`. It then writes a software-control table for the 4313 EPA rev0 FEM case unless Bluetooth FEM flags make the table unknown. Finally, it invokes RF power loading, rewrites the RF power table by read/write back, and clears the PAPD compensation table to `0x80000`.

## Dependencies

- Includes `b43.h`, `tables_phy_lcn.h`, `phy_common.h`, and `phy_lcn.h`.
- Uses `b43_phy_read`, `b43_phy_write`, `b43_current_band`, `b43err`, and `B43_WARN_ON`.
- Depends on `struct ssb_sprom`, SPROM board flags `B43_BFL_FEM` and `B43_BFH_FEM_BT`, and band constant `NL80211_BAND_2GHZ`.
- Uses LCN-specific registers `B43_PHY_LCN_TABLE_ADDR`, `B43_PHY_LCN_TABLE_DATALO`, and `B43_PHY_LCN_TABLE_DATAHI`.

## Integration Points

LCN PHY initialization code calls `b43_phy_lcn_tables_init` to seed hardware tables. Other LCN-specific calibration code can use the table accessors declared in `tables_phy_lcn.h` for targeted table updates. The initializer integrates SPROM board configuration with static table programming to select the only known TX gain/software-control path in this source.

## Risks

- Unknown card configurations only log errors for TX gain and software-control tables; initialization continues with partial table state.
- `b43_phy_lcn_load_rfpower` currently reads RF gain/baseband multiplier information but leaves the calculated write to offset `0x240+i` as a TODO.
- Table 7 offsets `0xc0`, `0x140`, and `0x240` are hard-coded in several helpers, so mismatches with hardware documentation would affect RF power and gain calibration.
- Bulk helpers cast byte buffers to `u16 *` and `u32 *`; caller alignment and element type must match the encoded access width.

## Test/Build Signals

- Build coverage verifies type/register availability and the 128-entry TX gain loop through `B43_LCNTAB_TX_GAIN_SIZE`, but this file does not use explicit `BUILD_BUG_ON` checks for static table sizes.
- Runtime signals include `B43_WARN_ON` for invalid access encodings and `b43err` messages for unknown TX gain or SW control tables.
- Hardware validation should include LCN-PHY 2 GHz FEM devices and non-FEM/BT-FEM configurations to confirm expected table programming and diagnostic paths.
