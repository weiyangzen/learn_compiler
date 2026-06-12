# Research: sources/linux/drivers/net/wireless/ath/ath10k/testmode.h

## Purpose
Provides the public testmode interface used by ath10k core/mac/WMI paths and compiles to stubs when cfg80211 testmode is disabled.

## Important APIs/Data Structures
Declares `ath10k_testmode_destroy()`, `ath10k_tm_event_wmi()`, and `ath10k_tm_cmd()` for enabled builds. Disabled builds provide inline no-op implementations: destroy does nothing, WMI events are not consumed, and commands return success.

## Control Flow
The header uses `CONFIG_NL80211_TESTMODE` preprocessor flow. Callers can invoke testmode hooks without local ifdefs; build configuration selects real behavior or stubs.

## Dependencies
Includes `core.h` for `struct ath10k` and related mac80211/skb types. Real implementations depend on `testmode.c`.

## Integration Points
mac80211 testmode command handling calls `ath10k_tm_cmd`. WMI event dispatch can ask `ath10k_tm_event_wmi` whether UTF mode consumed an event. Device teardown can call `ath10k_testmode_destroy` unconditionally.

## Risks
The disabled stub for `ath10k_tm_cmd` returns 0, so callers must ensure cfg80211 only exposes testmode when configured. A mismatch between build options and user expectations can make factory tooling appear unavailable rather than failing at compile time.

## Test/Build Signals
Compile both with and without `CONFIG_NL80211_TESTMODE`. Enabled runtime signals come from netlink testmode commands and UTF firmware events; disabled builds should have no testmode user interface.
