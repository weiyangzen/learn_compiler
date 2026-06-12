# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851b_table.h

## Purpose

`rtw8851b_table.h` is the public declaration point for RTL8851B chip parameter tables. It does not define data itself; it tells chip and bus implementation files that the baseband, RF, NCTL, transmit-power tracking, and RFE parameter tables exist elsewhere and share the common `rtw89` table types from `core.h`.

The header lets the RTL8851B chip-info implementation bind large generated or hardware-specified table objects without forcing every user of the chip header to include their definitions.

## Important APIs and Data Structures

The file exports declarations for `struct rtw89_phy_table` objects:

- `rtw89_8851b_phy_bb_table` for baseband initialization.
- `rtw89_8851b_phy_bb_gain_table` for baseband gain setup.
- `rtw89_8851b_phy_radioa_table` for RF path A register setup.
- `rtw89_8851b_phy_nctl_table` for NCTL programming.

It also declares `rtw89_8851b_trk_cfg`, a `struct rtw89_txpwr_track_cfg` used by thermal/TSSI power tracking logic, plus `rtw89_8851b_dflt_parms` and `rtw89_8851b_rfe_parms_conf[]`, which describe default and selectable RFE transmit-power/front-end parameters.

## Control Flow

There is no executable control flow in this header. The practical flow is compile-time linkage: chip setup code includes this header, places these symbols into an RTL8851B `struct rtw89_chip_info`, and later common PHY/RFK/txpower code consumes the referenced tables through generic `rtw89` helpers.

## Dependencies

The only local dependency is `core.h`, which supplies the table and RFE type declarations. The declared objects are expected to be defined by another RTL8851B table translation unit; this header deliberately does not include the heavy generated table content.

## Integration Points

The integration point is the RTL8851B chip information path. The `rtw89_chip_info` instance for 8851B can reference these declarations for `.bb_table`, `.bb_gain_table`, `.rf_table`, `.nctl_table`, `.dflt_parms`, `.rfe_parms_conf`, and transmit-power tracking configuration.

Because both `rtw8851be.c` and `rtw8851bu.c` select `rtw8851b_chip_info`, their PCI and USB devices indirectly rely on the tables declared here during hardware initialization.

## Risks

The header is small, but symbol/type drift is high impact. If any declaration stops matching its definition, the driver can fail to link or, worse, bind the wrong table shape to chip initialization.

The names encode path and chip assumptions. RTL8851B appears to expose only `radioa` here, so blindly copying two-path 8852A patterns into this header would misrepresent the hardware.

The RFE configuration array has no size in the declaration, so users must rely on sentinel or external sizing conventions from the defining file.

## Test/Build Signals

The primary build signal is successful compilation and linking of RTL8851B driver objects that include this header and consume these external symbols.

Runtime signals are indirect: successful 8851B probe, firmware/table initialization, RF path setup, transmit-power calibration, and RFE selection all indicate the declarations still match their definitions and expected chip-info wiring.
