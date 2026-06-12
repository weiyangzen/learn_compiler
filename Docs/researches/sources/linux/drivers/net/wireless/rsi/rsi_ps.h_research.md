# Research: sources/linux/drivers/net/wireless/rsi/rsi_ps.h

## Purpose
`rsi_ps.h` defines RSI power-save state, default power-save timings, sleep request payloads, and the public power-save helper API.

## Important APIs/Data Structures
`enum ps_state` tracks request/confirm state from `PS_NONE` through enable/disable request sent and `PS_ENABLED`. `struct ps_sleep_params` is the packed firmware payload for sleep enablement, type, connected sleep, listen interval beacon count, wakeup type, and sleep duration. `struct rsi_ps_info` stores driver policy fields such as thresholds, hysteresis, listen interval, DTIM duration, and deep-sleep wake period.

## Control Flow
Callers initialize defaults with `rsi_default_ps_params()`, configure U-APSD with `rsi_conf_uapsd()`, request enable/disable through `rsi_enable_ps()` or `rsi_disable_ps()`, and complete transitions when firmware confirmations are parsed by `rsi_handle_ps_confirm()`.

## Dependencies
The declarations depend on `struct rsi_hw`, `struct ieee80211_vif`, fixed-width kernel integer types, and the management structures in `rsi_mgmt.h` that embed `ps_sleep_params`.

## Integration Points
This header integrates mac80211 virtual interface state with firmware sleep/wake commands. It is used by the RSI management path and by suspend or dynamic power-save logic that must coordinate host queues and firmware state.

## Risks
Power-save bugs can strand the chip asleep or report an incorrect state to mac80211. Default intervals and confirmation indexes are firmware ABI details, so changing constants without matching firmware behavior is risky. The spelling `tx_hysterisis`/`rx_hysterisis` appears in the ABI-facing info structure and should not be casually renamed.

## Test/Build Signals
Signals include clean builds of RSI PS code, successful PS enable/disable confirmation handling, U-APSD association tests, suspend/resume smoke tests, and traffic tests verifying the device wakes for beacons and data.
