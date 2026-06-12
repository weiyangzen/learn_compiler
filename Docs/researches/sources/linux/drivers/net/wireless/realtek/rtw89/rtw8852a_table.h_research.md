# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.h

## Purpose

`rtw8852a_table.h` is the public declaration header for RTL8852A PHY/RF parameter tables. It does not implement behavior; it lets chip code refer to table objects that are defined in the matching table translation units.

## Important APIs and Data Structures

The file exports six table symbols: `rtw89_8852a_phy_bb_table`, `rtw89_8852a_phy_radioa_table`, `rtw89_8852a_phy_radiob_table`, `rtw89_8852a_phy_nctl_table`, `rtw89_8852a_trk_cfg`, and `rtw89_8852a_dflt_parms`. Their types come from `core.h`: `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms`.

## Control Flow

There is no runtime control flow in this header. Inclusion establishes compile-time linkage from RTL8852A chip setup code to BB, RF path A, RF path B, noise-control, transmit-power tracking, and default RFE parameter data.

## Dependencies

The only local include is `core.h`, which supplies the table and parameter structure declarations. The header also depends on matching external definitions being linked from the RTL8852A table sources.

## Integration Points

The exported table symbols are consumed by RTL8852A chip information and initialization paths. The expected integration is through chip descriptors that point `bb_table`, `rf_table`, `nctl_table`, tracking configuration, and default RFE parameters at these objects.

## Risks

Because this is an `extern` header, the main risks are symbol/type drift and stale declarations. If a table definition changes name or type without updating this header, chip code fails to link or compiles against an incompatible declaration.

The header does not encode table sizes or revision metadata, so table/content compatibility is enforced outside this file.

## Test and Build Signals

Useful build signal is a kernel or subtree build that includes RTL8852A chip code and its table objects. Link errors for any `rtw89_8852a_*` symbol indicate declaration/definition mismatch. There is no standalone runtime test surface in this file.
