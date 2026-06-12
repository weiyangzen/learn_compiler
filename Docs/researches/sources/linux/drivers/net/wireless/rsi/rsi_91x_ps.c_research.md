# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_ps.c

## Purpose
`rsi_91x_ps.c` implements the small power-save state machine for RSI 91x WLAN firmware. It sets default power-save parameters, sends enable/disable/U-APSD updates through management commands, and updates local state when firmware confirms sleep or wake requests.

## Important APIs/data structures
- `str_psstate()` renders `enum ps_state` values for logging.
- `rsi_modify_ps_state()` changes `adapter->ps_state` and logs the transition.
- `rsi_default_ps_params()` initializes `adapter->ps_info` with default sleep type, connected sleep mode, number of beacons per listen interval, listen interval, and deep-sleep wake period.
- `rsi_enable_ps()` sends a firmware power-save enable request and transitions from `PS_NONE` to `PS_ENABLE_REQ_SENT`.
- `rsi_disable_ps()` sends a firmware wake request and transitions from `PS_ENABLED` to `PS_DISABLE_REQ_SENT`.
- `rsi_conf_uapsd()` refreshes U-APSD configuration by temporarily disabling and re-enabling power save when PS is already enabled.
- `rsi_handle_ps_confirm()` consumes firmware confirmations and moves `PS_ENABLE_REQ_SENT` to `PS_ENABLED` or `PS_DISABLE_REQ_SENT` to `PS_NONE`.

## Control flow
Common initialization calls `rsi_default_ps_params()` once after allocating the adapter. mac80211 configuration changes call `rsi_enable_ps()` or `rsi_disable_ps()` from `rsi_mac80211_config()` under `adapter->ps_lock` when mac80211 toggles `IEEE80211_CONF_PS` and no AP VAP is present.

`rsi_enable_ps()` refuses to proceed unless the current local state is `PS_NONE`. It sends `rsi_send_ps_request(adapter, true, vif)` and, only on success, records `PS_ENABLE_REQ_SENT`. The driver does not consider power save active until the firmware confirmation arrives. `rsi_disable_ps()` is symmetric: it requires `PS_ENABLED`, sends `rsi_send_ps_request(adapter, false, vif)`, and records `PS_DISABLE_REQ_SENT`.

Firmware confirmation frames are handled by `rsi_handle_ps_confirm()`, which extracts the confirmation type from `PS_CONFIRM_INDEX`. `RSI_SLEEP_REQUEST` confirms an enable request and moves state to `PS_ENABLED`. `RSI_WAKEUP_REQUEST` confirms a disable request and moves state to `PS_NONE`. Unknown confirmation types are logged and treated as errors.

U-APSD changes are handled by `rsi_conf_uapsd()`. If power save is not enabled, it returns without action. Otherwise it sends a disable request followed by an enable request, causing firmware to refresh PS parameters with the current `common->uapsd_bitmap`.

## Dependencies
- Power-save definitions from `rsi_ps.h`, including `enum ps_state`, default listen/deep-sleep constants, and confirmation indexes.
- Management command `rsi_send_ps_request()` from `rsi_mgmt.h`.
- Shared adapter/common definitions and logging from `rsi_main.h`, `rsi_common.h`, and `rsi_debugfs.h`.
- mac80211 VIF data to address the correct connected station interface.

## Integration points
- Called by `rsi_91x_main.c` during common adapter initialization.
- Called by `rsi_91x_mac80211.c` when mac80211 toggles PS or association/U-APSD state changes.
- Confirmation path is reached from `rsi_91x_mgmt.c` when firmware sends `WAKEUP_SLEEP_REQUEST` confirmation frames.
- Transport modules do not call this file directly; they carry the resulting firmware requests through normal management TX.

## Risks
- State changes are local and confirmation-driven; dropped confirmations can leave the driver stuck in request-sent states.
- Enable/disable functions only validate local state, so callers must avoid concurrent PS operations. mac80211 uses `ps_lock`, but other paths such as WoWLAN must respect ordering.
- `rsi_conf_uapsd()` does not update `adapter->ps_state` around its disable/enable refresh; it relies on firmware request success and current enabled state.
- Returning early for invalid states logs an error but does not recover; repeated mac80211 changes may be ignored until state is corrected.

## Test/build signals
- Build signal: the file must compile with the current `rsi_ps.h` definitions and management prototype for `rsi_send_ps_request()`.
- Runtime success signals: PS default values appear in firmware requests, enabling PS produces a sleep confirmation and `PS_ENABLED`, disabling produces a wake confirmation and `PS_NONE`, and U-APSD changes send the disable/enable pair.
- Failure signals: unknown PS confirmation type, enable request while not in `PS_NONE`, disable request while not in `PS_ENABLED`, or repeated request-sent state with no firmware confirmation.
