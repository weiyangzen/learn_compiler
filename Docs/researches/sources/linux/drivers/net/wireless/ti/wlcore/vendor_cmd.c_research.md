# Research: sources/linux/drivers/net/wireless/ti/wlcore/vendor_cmd.c

## Purpose
`vendor_cmd.c` registers TI nl80211 vendor commands and vendor events for wlcore smart-config support. It parses vendor netlink attributes, validates device state, resumes the device through runtime PM, and forwards requests to chip-family smart-config operations via `hw_ops` wrappers.

## Important APIs/Data Structures
- `wlcore_vendor_attr_policy[]` defines accepted netlink attributes for this file: `WLCORE_VENDOR_ATTR_FREQ` as `NLA_U32`, `WLCORE_VENDOR_ATTR_GROUP_ID` as `NLA_U32`, and `WLCORE_VENDOR_ATTR_GROUP_KEY` as binary data capped at `WLAN_MAX_KEY_LEN`.
- Command handlers:
  - `wlcore_vendor_cmd_smart_config_start()` requires `GROUP_ID` and calls `wlcore_smart_config_start()`.
  - `wlcore_vendor_cmd_smart_config_stop()` calls `wlcore_smart_config_stop()`.
  - `wlcore_vendor_cmd_smart_config_set_group_key()` requires `GROUP_ID` and `GROUP_KEY`, then calls `wlcore_smart_config_set_group_key()`.
- `wlcore_vendor_commands[]` maps TI OUI subcommands to `wiphy_vendor_command` entries with `WIPHY_VENDOR_CMD_NEED_NETDEV` and `WIPHY_VENDOR_CMD_NEED_RUNNING`.
- `wlcore_vendor_events[]` advertises smart-config sync and decode vendor events.
- `wlcore_set_vendor_commands()` installs command and event arrays into `struct wiphy`.

## Control Flow
Each handler gets `struct wl1271 *wl` from `wiphy_to_ieee80211_hw(wiphy)->priv`. Start and set-key handlers reject missing vendor data, parse attributes with `nla_parse_deprecated()`, and reject missing required fields before locking `wl->mutex`.

Inside the mutex, handlers require `wl->state == WLCORE_STATE_ON`, resume the device with `pm_runtime_resume_and_get()`, call the relevant smart-config wrapper, then drop the runtime PM reference using `pm_runtime_put_autosuspend()`. The stop handler skips netlink parsing because it has no required payload.

At initialization time, wlcore calls `wlcore_set_vendor_commands()`, which assigns static arrays and counts to the wiphy so cfg80211 can dispatch vendor requests.

## Dependencies
- Kernel APIs: cfg80211/wiphy vendor command infrastructure, netlink attribute parsing, `nla_policy`, runtime PM, and mac80211 `wiphy_to_ieee80211_hw()`.
- wlcore APIs: `struct wl1271`, `WLCORE_STATE_ON`, debug logging, and smart-config wrappers in `hw_ops.h`.
- Header constants from `vendor_cmd.h`: `TI_OUI`, command IDs, attribute IDs, and event IDs.
- Lower chip-family `wlcore_ops` must implement or safely reject smart-config operations.

## Integration Points
- `wlcore/main.c` calls `wlcore_set_vendor_commands(wl->hw->wiphy)` during IEEE80211/wiphy setup.
- `hw_ops.h` wrappers route smart-config start/stop/key operations to `wl->ops`.
- Userspace uses nl80211 vendor commands with TI OUI `0x080028` and the subcommand IDs from `vendor_cmd.h`.
- Vendor events advertised here are the event IDs userspace can subscribe to for smart-config progress.

## Risks
- The policy array includes `FREQ`, but no handler uses it; userspace may assume frequency affects smart-config when this file ignores it.
- `WLCORE_VENDOR_ATTR_PSK` and `WLCORE_VENDOR_ATTR_SSID` are defined in the header but have no policy entries here, so parsing does not accept them for these commands.
- The handlers hold `wl->mutex` while doing runtime PM and firmware operations. Any smart-config implementation must preserve wlcore lock ordering.
- On `pm_runtime_resume_and_get()` failure, the code exits without calling `pm_runtime_put_*()`, which is correct for this API but easy to break if refcount semantics change.
- There is no explicit check for `wl->ops` smart-config callback presence in this file; safety depends on the wrappers.

## Test/Build Signals
- Build requires cfg80211 vendor command fields, netlink policy APIs, and `WIPHY_VENDOR_CMD_NEED_*` flags matching the kernel version.
- Runtime testing should send valid and invalid nl80211 vendor commands for start, stop, and set-group-key, checking missing-data `-EINVAL`, parsed group ID/key length, runtime-PM resume behavior, and lower-driver return propagation.
- Registration can be checked by verifying the wiphy exposes three TI vendor commands and two TI vendor events after wlcore probe.
