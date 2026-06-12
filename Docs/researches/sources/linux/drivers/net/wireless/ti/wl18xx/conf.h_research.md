# Research: sources/linux/drivers/net/wireless/ti/wl18xx/conf.h

## Purpose
Defines wl18xx configuration-file metadata, private configuration structures, PHY/board parameters, HT mode settings, AP sleep settings, and SG coexistence parameter indices.

## Important APIs and Data Structures
- `WL18XX_CONF_MAGIC`, `WL18XX_CONF_VERSION`, and `WL18XX_CONF_SIZE` describe the binary configuration file expected by `wl18xx_load_conf_file`.
- `struct wl18xx_mac_and_phy_params` is copied to firmware PHY init memory and contains FEM, antenna, pin mux, power, clock, board, saturation, and trace-loss values.
- `enum wl18xx_ht_mode` and `struct wl18xx_ht_settings` configure default, wide, or SISO20 HT behavior.
- `struct conf_ap_sleep_settings` configures AP duty-cycle sleep thresholds.
- `struct wl18xx_priv_conf` aggregates HT, PHY, and AP sleep config.
- `enum wl18xx_sg_params` maps wl18xx-specific soft-gemini/coexistence configuration indices.

## Control Flow
This header has no executable logic. `main.c` loads binary config into these structures or falls back to defaults, applies module parameter overrides, writes PHY config to firmware memory, and uses HT/AP sleep settings during setup and ACX configuration.

## Dependencies
- Depends on common wlcore configuration size/version macros and SG parameter capacity.
- Structs are consumed by `wl18xx/main.c`, `wl18xx/acx.c`, and debugfs config export.

## Integration Points
The binary config file layout is `wlcore_conf_file` core config followed by `struct wl18xx_priv_conf`. Debugfs `conf` read reconstructs this layout. `wl18xx_set_mac_and_phy` copies the PHY struct wholesale to firmware memory.

## Risks
- `wl18xx_mac_and_phy_params` is firmware ABI-sensitive and guarded in main by a `BUILD_BUG_ON` against PHY init memory size.
- Changing config size/version requires matching firmware/config binary updates.
- SG enum indices must remain aligned with firmware expectations and common wlcore SG array size.

## Test/Build Signals
- Build signals include `BUILD_BUG_ON` checks in setup/pre-upload paths.
- Runtime signals include successful config file load, absence of magic/version/size errors, valid board type handling, and successful PHY init write.
