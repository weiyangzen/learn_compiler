# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/rf.c

## Purpose
`rf.c` implements the RTL8192EE RF6052-specific RF setup helpers. It configures RF path count, loads per-path radio parameter tables, and updates RF channel-bandwidth register state for 20 MHz versus 20/40 MHz operation.

## Important APIs/Data Structures
- `rtl92ee_phy_rf6052_set_bandwidth()` updates `RF_CHNLBW` on RF path A and B according to the requested HT channel width.
- `rtl92ee_phy_rf6052_config()` chooses one or two total RF paths based on `rtlphy->rf_type` and invokes the parameter-file loader.
- `_rtl92ee_phy_rf6052_config_parafile()` prepares the RF serial interface, calls `rtl92ee_phy_config_rf_with_headerfile()` for each supported path, restores RF environment bits, and reports failure.
- Uses `rtl_phy::rfreg_chnlval`, `rtl_phy::num_total_rfpath`, and `rtl_phy::phyreg_def`.

## Control Flow
During initialization, `rtl92ee_phy_rf6052_config()` sets `num_total_rfpath` to one for `RF_1T1R` or two otherwise, then iterates RF paths in `_rtl92ee_phy_rf6052_config_parafile()`. Each path saves RFENV state, enables RF interface paths, forces address/data length settings, loads the path-specific RF table through `phy.c`, restores RFENV, and exits early if table programming fails.

At runtime bandwidth changes call `rtl92ee_phy_rf6052_set_bandwidth()`, which updates cached channel values and writes `RF_CHNLBW` for both RF paths. 20 MHz sets both bits 10 and 11; 20/40 MHz sets bit 10 only.

## Dependencies
- Includes shared `wifi.h` and local `reg.h`, `def.h`, `phy.h`, `rf.h`, and `dm.h`.
- Depends on BB/RF access helpers from `phy.c`, especially `rtl92ee_phy_config_rf_with_headerfile()`.
- Uses register masks such as `BRFSI_RFENV`, `B3WIREADDREAALENGTH`, `B3WIREDATALENGTH`, `RF_CHNLBW`, and `RFREG_OFFSET_MASK`.

## Integration Points
- Called by `rtl92ee_phy_rf_config()` in `phy.c` during hardware initialization.
- Called by `rtl92ee_phy_set_bw_mode_callback()` in `phy.c` after MAC and BB bandwidth bits are updated.
- Shares RF channel cached values initialized later by `hw.c` after RF configuration.

## Risks
- Only paths A and B are configured; paths C and D are recognized in switches but effectively skipped.
- Bandwidth changes write both path A and B even if total RF path count is one, which assumes path B access is harmless for 1T1R configurations.
- RF interface setup/restoration uses path-dependent bit masks; a mismatch can leave RF serial access broken for later operations.
- Unknown bandwidth values only log an error and leave prior RF state intact.

## Test/Build Signals
- Build coverage checks the RF API against `rf.h` and the BB/RF register symbols against `reg.h`.
- Runtime debug output reports per-radio configuration failures and unknown bandwidth requests.
