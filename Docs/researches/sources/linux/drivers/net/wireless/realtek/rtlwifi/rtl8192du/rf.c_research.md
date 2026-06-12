# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.c

## Purpose
This file configures the RTL8192DU RF6052 radio paths and handles special dual-MAC/dual-PHY cases where one MAC temporarily powers or programs the other PHY/radio. It is the RF setup bridge between PHY initialization and per-path radio table loading.

## Important APIs/Data Structures
- `rtl92du_phy_enable_anotherphy()` enables BB/RF power for the other PHY when dual-PHY setup requires cross-access.
- `rtl92du_phy_powerdown_anotherphy()` powers down the other PHY path after temporary configuration when the peer MAC is not active.
- `rtl92du_phy_rf6052_config()` selects RF path count, programs RF serial interface parameters, loads radio A/B tables, restores RF environment bits, and optionally powers down temporary paths.
- Uses `struct rtl_priv`, `struct rtl_hal`, `struct rtl_phy`, and `struct bb_reg_def`.
- Uses RF path constants such as `RF90_PATH_A` and `RF90_PATH_B`, and RF content selectors `radioa_txt` and `radiob_txt`.

## Control Flow
`rtl92du_phy_rf6052_config()` sets `rtlphy->num_total_rfpath` based on RF type, then checks dual-MAC/dual-PHY mode. In DMDP cases, MAC0 may enable PHY1 to load radio B for 2.4 GHz, while MAC1 may enable PHY0 to load radio A for 5 GHz.

For each selected RF path, the function saves RF environment state, enables RF serial access, configures address/data length, calls `rtl92du_phy_config_rf_with_headerfile()` with the appropriate radio table, restores the saved environment state, and aborts on failure. After temporary cross-PHY programming, it powers down the helper PHY if the peer MAC is still inactive.

## Dependencies
- Includes rtlwifi core declarations, RTL8192D register constants, common PHY definitions, and local `phy.h`/`rf.h`.
- Depends on low-level `rtl_read_*`, `rtl_write_*`, `rtl_get_bbreg`, and `rtl_set_bbreg` hardware helpers.
- Delegates actual table writes to `phy.c` through `rtl92du_phy_config_rf_with_headerfile()`.

## Integration Points
- Called by `rtl92du_phy_rf_config()` in `phy.c`.
- Exported through `rf.h` for local PHY setup code.
- Mutates `rtlhal->during_mac0init_radiob` and `rtlhal->during_mac1init_radioa`, which are consumed by register-access paths to route writes correctly during cross-PHY programming.

## Risks
- The function changes loop variables and RF path count inside the RF path loop for dual-PHY cases; this is intentional but fragile.
- Cross-PHY register masks must match the active MAC/interface, or the wrong radio may be powered or programmed.
- Early return when the other MAC is already on assumes radio tables have already been loaded by that interface.
- Failure to restore RF environment bits after table loading can leave the radio interface in an unexpected state.

## Test/Build Signals
- Build signal: `rtl92du_phy_rf6052_config()` must link with `phy.c` table-loading routines and common register macros.
- Runtime signals include successful RF init logs for both single-MAC and dual-MAC modes, working 2.4 GHz and 5 GHz association, and no "Radio Fail" trace during initialization.
- Hardware coverage should include probing only one USB interface, probing both interfaces, and disconnecting one interface after shared RF setup.
