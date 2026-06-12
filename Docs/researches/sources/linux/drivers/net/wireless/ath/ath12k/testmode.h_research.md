# Research: sources/linux/drivers/net/wireless/ath/ath12k/testmode.h

## Purpose
This header declares the ath12k testmode interface used when nl80211 testmode support is enabled and provides no-op stubs when it is disabled.

## Important APIs and Data Structures
- `ath12k_tm_wmi_event_unsegmented()` forwards unsegmented firmware testmode events.
- `ath12k_tm_process_event()` handles segmented FTM firmware events.
- `ath12k_tm_cmd()` is the command entry point for cfg80211 testmode data.
- The prototypes depend on `struct ath12k_base`, `struct ath12k_wmi_ftm_event`, `struct ieee80211_hw`, and `struct ieee80211_vif`.

## Control Flow
There is no runtime control flow in this header. Preprocessor flow gates declarations behind `CONFIG_NL80211_TESTMODE`; otherwise inline stubs compile away event handling and make `ath12k_tm_cmd()` return success.

## Dependencies
The header includes `core.h` and `hif.h` for ath12k core types and transport-related declarations. It depends on kernel configuration symbol `CONFIG_NL80211_TESTMODE` to select real declarations or stubs.

## Integration Points
Core WMI receive paths can include this header without adding their own `CONFIG_NL80211_TESTMODE` conditionals. mac80211 ops can call `ath12k_tm_cmd()` through a uniform signature whether or not testmode is built.

## Risks
The disabled stub for `ath12k_tm_cmd()` returns zero, which can mask unsupported testmode calls if higher layers expose the hook unexpectedly. Since the real functions are not declared when testmode is disabled, any direct code expecting side effects must tolerate no-op behavior.

## Test and Build Signals
Compile with `CONFIG_NL80211_TESTMODE=y` or `m` to validate the real implementation linkage. Compile with it disabled to validate stub compatibility and absence of unresolved references.
