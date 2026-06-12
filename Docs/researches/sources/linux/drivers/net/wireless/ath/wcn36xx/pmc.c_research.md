# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/pmc.c

## Purpose

`pmc.c` implements WCN36xx power-management controller helpers for beacon-mode power save (BMPS) and null-packet keep-alive setup. It is a small bridge between driver VIF power state and SMD/HAL firmware requests.

## Important APIs/Data Structures

- `WCN36XX_BMPS_FAIL_THREHOLD` defines how many failed BMPS entry attempts are tolerated before reporting connection loss.
- `wcn36xx_pmc_enter_bmps_state(struct wcn36xx *wcn, struct ieee80211_vif *vif)` requests firmware BMPS entry and updates VIF state on success.
- `wcn36xx_pmc_exit_bmps_state(struct wcn36xx *wcn, struct ieee80211_vif *vif)` exits BMPS if the VIF is currently in BMPS.
- `wcn36xx_enable_keep_alive_null_packet(struct wcn36xx *wcn, struct ieee80211_vif *vif)` enables firmware null-packet keep-alive through SMD.
- `struct wcn36xx_vif` fields used here include `pw_state` and `bmps_fail_ct`.

## Control Flow

BMPS entry calls `wcn36xx_smd_enter_bmps()`. On success it logs entry, sets `vif_priv->pw_state = WCN36XX_BMPS`, resets the failure count, and enables `IEEE80211_VIF_BEACON_FILTER` in `vif->driver_flags`. On failure it logs an error, increments `bmps_fail_ct`, and once the threshold comparison trips it calls `ieee80211_connection_loss()` and resets the counter.

BMPS exit first checks whether the VIF is actually in `WCN36XX_BMPS`. If not, it logs that no exit is needed and returns `-EALREADY`. Otherwise it sends `wcn36xx_smd_exit_bmps()`, marks the VIF as `WCN36XX_FULL_POWER`, clears `IEEE80211_VIF_BEACON_FILTER`, and returns success.

Keep-alive setup logs the function name and calls `wcn36xx_smd_keep_alive_req()` with `WCN36XX_HAL_KEEP_ALIVE_NULL_PKT`.

## Dependencies

- Includes `wcn36xx.h`, which provides driver-private structures, logging, VIF conversion helpers, SMD prototypes, HAL constants, mac80211 types, and errno values.
- Relies on `pmc.h` definitions for `enum wcn36xx_power_state` through driver includes.
- Uses mac80211 `ieee80211_connection_loss()` and `IEEE80211_VIF_BEACON_FILTER`.

## Integration Points

- `main.c` calls BMPS entry/exit from `wcn36xx_change_ps()` when mac80211 toggles power save.
- `main.c` calls `wcn36xx_enable_keep_alive_null_packet()` after successful association setup.
- SMD firmware functions execute the actual HAL power-state and keep-alive requests.
- VIF power state is shared with other driver code through `struct wcn36xx_vif`.

## Risks

- The comment notes that the TX chain should be clean before BMPS entry, but the function does not enforce that. Entering BMPS with pending TX may cause firmware refusal or latency.
- The failure threshold check uses post-increment equality, so the connection-loss trigger occurs after the counter reaches the threshold value during a failed attempt; changing this can alter recovery timing.
- `wcn36xx_smd_exit_bmps()` return value is ignored, so host state may move to full power even if firmware exit fails.
- Beacon filtering flags are toggled based on host-side BMPS state; mismatch with firmware can affect beacon handling and connection stability.

## Test/Build Signals

- Build signals: PMC helpers link with main/mac80211 power-save paths and SMD keep-alive/BMPS APIs.
- Runtime signals: entering power save sets BMPS state and beacon filtering, exiting clears both, repeated BMPS failures eventually report connection loss, and association enables null-packet keep-alive.
- Power tests should cover idle station power save, software scan interaction through `main.c`, association timing before first beacon, and resume to full-power traffic.
