# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/rf.h

## Purpose
This header declares RTL8192CU RF6052 radio operations and RF power limits. It is the local interface between PHY/hardware setup, RF power programming, and HAL registration.

## Important APIs/Data Structures
Constants are `RF6052_MAX_TX_PWR` and `RF6052_MAX_PATH`. Declared APIs include `rtl92cu_phy_rf6052_set_bandwidth`, `rtl92c_phy_rf6052_set_cck_txpower`, `rtl92c_phy_rf6052_set_ofdm_txpower`, `rtl92cu_phy_rf6052_config`, `rtl92cu_phy_config_rf_with_headerfile`, `rtl92cu_phy_rf6052_set_cck_txpower`, and `rtl92cu_phy_rf6052_set_ofdm_txpower`.

## Control Flow
The header has no executable flow. It allows PHY and HAL code to call RF6052 setup and TX power functions implemented in `rf.c` and table-loading functions implemented in `phy.c`.

## Dependencies
The prototypes depend on `struct ieee80211_hw`, `enum radio_path`, and shared Realtek RF/PHY constants from the include stack.

## Integration Points
`phy.c`, `hw.c`, and `sw.c` include this header. `sw.c` registers the CU-specific RF6052 callbacks in `rtl8192cu_hal_ops`, and `phy.c` calls the bandwidth helper during channel-width changes.

## Risks
The header contains both `rtl92c_` and `rtl92cu_` declarations for similarly named TX power functions, so call sites must use the intended USB variant. Power constants must match hardware maximums.

## Test/Build Signals
Successful compilation verifies prototype consistency. Runtime validation includes RF config table load, channel-width switching, and per-channel CCK/OFDM power updates.
