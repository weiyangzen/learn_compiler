# Research: sources/linux/drivers/net/wireless/ath/ath10k/wow.h

## Purpose

`wow.h` is the ath10k Wake-on-Wireless public header. It defines the per-device WoW state stored in `struct ath10k`, declares the PM-enabled WoW entry points, and provides a no-op init stub when power-management support is not compiled.

## Important APIs and data structures

`struct ath10k_wow` contains `max_num_patterns`, the firmware wakeup completion `wakeup_completed`, and a mutable `struct wiphy_wowlan_support wowlan_support` advertised to cfg80211. `max_num_patterns` gates how many pattern slots cleanup and cfg80211 advertisement can expose. `wakeup_completed` is waited on by resume-side firmware wakeup handling.

When `CONFIG_PM` is enabled, the header declares `ath10k_wow_init()`, `ath10k_wow_op_suspend()`, `ath10k_wow_op_resume()`, and `ath10k_wow_op_set_wakeup()`. Without `CONFIG_PM`, only `ath10k_wow_init()` remains as an inline function returning success, allowing non-PM builds to call init code without linking WoW operations.

## Control flow

The header itself has no runtime flow, but it controls compile-time flow. PM builds use the implementation in `wow.c` for initialization, suspend, resume, and device wakeup toggling. Non-PM builds bypass WoW initialization work through the inline stub and do not expose suspend/resume declarations from this header.

In PM builds, the expected lifecycle is driver/core initialization calling `ath10k_wow_init()`, mac80211 invoking `ath10k_wow_op_set_wakeup()` when wake capability changes, `ath10k_wow_op_suspend()` during system suspend with a cfg80211 WoWLAN request, and `ath10k_wow_op_resume()` during resume.

## Dependencies

The header depends on prior declarations of `struct ath10k`, `struct ieee80211_hw`, `struct cfg80211_wowlan`, `struct completion`, and `struct wiphy_wowlan_support` from ath10k and kernel wireless headers included by surrounding driver headers. It also depends on the build symbol `CONFIG_PM` to choose between real APIs and the stub.

## Integration points

`struct ath10k_wow` is embedded in the main ath10k device object and is initialized by `wow.c`. The declared operations are integrated into mac80211 driver callbacks from the ath10k MAC/core side. The `wowlan_support` member is assigned to `ar->hw->wiphy->wowlan`, linking driver capabilities to cfg80211 userspace-visible WoWLAN support.

The conditional stub is an integration point for non-PM configurations: callers can keep simple initialization paths while the Makefile omits `wow.o` unless PM is enabled.

## Risks

Because only `ath10k_wow_init()` has a non-PM stub, any code that unconditionally references suspend/resume/set-wakeup declarations must be compiled only under `CONFIG_PM`. Misplacing those references would break non-PM builds.

The state structure stores cfg80211-visible support data that `wow.c` mutates based on firmware services and decap mode. Callers must not assume `wowlan_support` is valid before `ath10k_wow_init()` has checked firmware feature and WMI service support.

## Test and build signals

The main build signal is successful compilation with both `CONFIG_PM=y/m` and `CONFIG_PM=n`. PM builds should link `wow.o` and resolve all declared APIs. Non-PM builds should compile callers through the inline init stub and avoid unresolved suspend/resume/set-wakeup references.

Runtime signals for this header are indirect: after init, cfg80211 should see the expected `wiphy->wowlan` capabilities when firmware supports WoW, and suspend/resume callbacks should use the shared `struct ath10k_wow` state without uninitialized completions or pattern limits.
