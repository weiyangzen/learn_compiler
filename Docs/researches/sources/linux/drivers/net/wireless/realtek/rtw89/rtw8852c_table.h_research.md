# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.h

## Purpose
This header declares the external parameter tables used by the RTL8852C rtw89 chip support code. It is a narrow contract file: it does not define behavior, but it lets the chip and bus-specific translation units reference BB, RF, NCTL, TSSI, transmit-power tracking, and default RFE parameter data that are defined elsewhere in the driver.

## Important APIs/Data Structures
- `struct rtw89_phy_table`: used for BB, BB gain, radio-A, radio-B, and NCTL initialization tables.
- `struct rtw89_phy_tssi_dbw_table`: declared as `rtw89_8852c_tssi_dbw_table` for TSSI DBW compensation data.
- `struct rtw89_txpwr_track_cfg`: declared as `rtw89_8852c_trk_cfg` for transmit-power tracking.
- `struct rtw89_rfe_parms`: declared as `rtw89_8852c_dflt_parms` for default RF front-end parameters.

## Control Flow
There is no runtime control flow in this file. Its include guard and `extern const` declarations participate in compile-time linkage. Consumers include this header, then the linker resolves the referenced table symbols from their defining translation units.

## Dependencies
The header includes `core.h`, which supplies the rtw89 core structure declarations used by all table types. It depends on matching definitions for every declared symbol. A mismatch between this header and the table definitions would surface as a compile or link failure.

## Integration Points
The declared tables are intended to feed chip-level initialization and calibration hooks for RTL8852C. They are likely referenced from chip-info structures and PHY setup routines that select the correct register programming data during device bring-up.

## Risks
The primary risk is ABI-style drift inside the driver: if table shapes change in `core.h` or if a declaration is removed without updating consumers, the module build can fail. Because this file exposes only declarations, content correctness depends entirely on the corresponding table definitions.

## Test/Build Signals
Good signals are successful compilation of the RTL8852C rtw89 objects and absence of unresolved externals for all `rtw89_8852c_*` table symbols. Runtime validation would be indirect: successful device initialization, RF table loading, and stable TSSI/txpower behavior on 8852C hardware.
