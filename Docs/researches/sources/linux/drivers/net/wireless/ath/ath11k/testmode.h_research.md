# Research: sources/linux/drivers/net/wireless/ath/ath11k/testmode.h

## Purpose

`testmode.h` declares the ath11k testmode command and WMI event entry points and supplies compile-time stubs when nl80211 testmode is disabled.

## Important APIs/Data Structures

- `ath11k_tm_wmi_event(struct ath11k_base *ab, u32 cmd_id, struct sk_buff *skb)` routes firmware test WMI events to the testmode layer.
- `ath11k_tm_cmd(struct ieee80211_hw *hw, struct ieee80211_vif *vif, void *data, int len)` handles userspace nl80211 testmode commands.
- Disabled-build stubs drop events and return success for commands.

## Control Flow

The header selects real declarations or inline stubs based on `CONFIG_NL80211_TESTMODE`. This lets the rest of the driver call testmode hooks without scattering feature-conditionals through call sites.

## Dependencies

The header includes `core.h` for ath11k core type context and depends on kernel networking types such as `struct sk_buff`, `struct ieee80211_hw`, and `struct ieee80211_vif` being available through the included driver/kernel headers.

## Integration Points

WMI event code can call `ath11k_tm_wmi_event()` when test events arrive from firmware. mac80211/cfg80211 testmode command plumbing can call `ath11k_tm_cmd()` for userspace requests. The stubs integrate disabled builds by preserving these call signatures.

## Risks

The disabled command stub returns `0`, so a caller that does not gate userspace exposure separately could treat unsupported testmode as success. The header intentionally hides implementation details, so buffer lifetime, locking, and state constraints are all enforced in `testmode.c`.

## Test/Build Signals

Build signals should include configurations with and without `CONFIG_NL80211_TESTMODE`. Enabled builds should link against `testmode.c`; disabled builds should have no unresolved testmode symbols and no firmware event side effects from the stubs.
