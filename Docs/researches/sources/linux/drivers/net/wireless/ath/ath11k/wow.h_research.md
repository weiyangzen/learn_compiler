# Research: sources/linux/drivers/net/wireless/ath/ath11k/wow.h

## Purpose
`wow.h` declares the ath11k WoWLAN state container, packet-header helper structure, constants, and public WoW entry points. It also provides no-op inline fallbacks when power management support is not compiled.

## Important APIs/Data Structures
- `struct ath11k_wow` stores `max_num_patterns`, the `wakeup_completed` completion, and a mutable `struct wiphy_wowlan_support` advertised to cfg80211.
- `struct rfc1042_hdr` models the LLC/SNAP header inserted when converting Ethernet packet patterns to 802.11 native Wi-Fi patterns.
- Constants define retry behavior and firmware-facing capacity: `ATH11K_WOW_RETRY_NUM`, `ATH11K_WOW_RETRY_WAIT_MS`, and `ATH11K_WOW_PATTERNS`.
- With `CONFIG_PM`, the header declares init, suspend, resume, wakeup-toggle, enable, and wakeup APIs. Without `CONFIG_PM`, init/enable/wakeup compile to success stubs.

## Control Flow
This header does not implement runtime control flow. It gates whether WoW code is callable as a real PM feature or compiled as harmless stubs. The real flow is implemented in `wow.c`: initialize support during device setup, configure wakeups during suspend, and wake/clean state during resume.

## Dependencies
The declarations depend on ath11k core types (`struct ath11k`, `struct ath11k_base`), mac80211 types (`struct ieee80211_hw`), cfg80211 WoWLAN types, completions, packed layout attributes, and `struct wiphy_wowlan_support`. The header intentionally avoids including those definitions directly in the shown file, relying on include order from ath11k users.

## Integration Points
- `wow.c` defines the non-stub functions declared here.
- Core/MAC setup calls `ath11k_wow_init()` to expose WoWLAN capabilities to wiphy.
- mac80211 suspend/resume hooks use `ath11k_wow_op_suspend()` and `ath11k_wow_op_resume()`.
- WMI code and headers rely on `struct rfc1042_hdr` layout for WoW pattern conversion constants.

## Risks
- Stubs return success when `CONFIG_PM` is disabled, so callers must not assume actual firmware WoW configuration occurred in non-PM builds.
- The header relies on external include order for several type declarations; moving it into a different include context could expose missing forward declarations/includes.
- `ATH11K_WOW_PATTERNS` must stay aligned with firmware resource limits and `wiphy_wowlan_support.n_patterns`.

## Test/Build Signals
- `CONFIG_PM=y` should compile and link against `wow.c`; `CONFIG_PM=n` should still compile all users through the inline stubs.
- Runtime signals are wiphy WoWLAN capability advertisement, successful device wake enable toggling, and completion of suspend/resume paths using the declared APIs.
