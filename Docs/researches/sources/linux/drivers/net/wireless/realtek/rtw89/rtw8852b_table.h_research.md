# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.h

## Purpose

`rtw8852b_table.h` is a narrow declaration header for RTL8852B PHY, RF, NCTL, TX power tracking, and default RFE parameter tables. It does not define table contents; it exposes table objects to chip implementation files that need to bind common 8852B hardware parameters into `struct rtw89_chip_info` or PHY setup routines.

## Important APIs and Data Structures

- `rtw89_8852b_phy_bb_table`: external `struct rtw89_phy_table` for baseband register programming.
- `rtw89_8852b_phy_bb_gain_table`: external `struct rtw89_phy_table` for BB gain programming.
- `rtw89_8852b_phy_radioa_table` and `rtw89_8852b_phy_radiob_table`: external RF path A/B `struct rtw89_phy_table` declarations.
- `rtw89_8852b_phy_nctl_table`: external NCTL table declaration.
- `rtw89_8852b_trk_cfg`: external `struct rtw89_txpwr_track_cfg` for TX power tracking behavior.
- `rtw89_8852b_dflt_parms`: external `struct rtw89_rfe_parms` declaration for default radio front-end parameters.

## Control Flow

There is no runtime control flow in this header. Inclusion makes the named table symbols visible to compilation units that populate chip descriptors or run PHY initialization. The header guard prevents duplicate declarations.

## Dependencies

The only direct dependency is `core.h`, which provides declarations for `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms`.

## Integration Points

This header is an integration surface between compiled 8852B table definitions and consumers such as the 8852B family chip setup. Bus-specific files in this work item use `rtw8852b.h` or `rtw8852bt.h` instead, but USB and PCI driver-info records ultimately point at chip data that can depend on this table family.

## Risks

- Because all symbols are extern declarations, mismatches with the defining C file would appear only at build or link time.
- Table selection is chip-family sensitive. Accidentally using these RTL8852B tables for the RTL8852BT path could be wrong when the BT variant intentionally leaves table pointers null or uses separate RFK table data.
- This file gives no dimensional metadata, so consumers rely on the table object definitions and parser contracts to agree.

## Test and Build Signals

- A module build should validate that all declared symbols are defined exactly once and have matching types.
- PHY initialization on 8852B hardware should proceed without unresolved table pointers or parser failures.
- The strongest negative signal would be link errors for any `rtw89_8852b_*` symbol or probe-time PHY initialization failures after table binding changes.
