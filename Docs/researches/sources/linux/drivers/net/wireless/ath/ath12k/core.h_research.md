# Research: sources/linux/drivers/net/wireless/ath/ath12k/core.h

## Purpose

`core.h` is the primary ath12k internal API and state definition header. It ties together bus, firmware, QMI, HTC, WMI, HAL, DP, CE, MAC, regulatory, debugfs, coredump, thermal, ACPI, WOW, MLO, and statistics state used across the driver.

## Important APIs and Data Structures

Important enums include hardware revisions, firmware modes, scan states, 11d states, hardware states, debug/device/group flags, crypto mode, WME access classes, and SMBIOS country-code policy. Important structures include skb control blocks, IRQ groups, SMBIOS BDF records, vif/link-vif/station/link-station objects, per-radio `struct ath12k`, mac80211 wrapper `struct ath12k_hw`, hardware group `struct ath12k_hw_group`, SoC/base `struct ath12k_base`, board data, capabilities, firmware stats, and MLO memory/timestamp helpers.

Public prototypes expose core allocation, initialization, firmware-ready handling, suspend/resume, board/regdb loading, hardware group management, coredump-related lifecycle, firmware stats management, reserved-memory lookup, and capacity helpers. Inline helpers convert between mac80211 and ath12k private structures, build firmware paths, map buses to strings, access hardware groups, and retrieve DP state.

## Control Flow

The header itself does not execute lifecycle logic, but its structures encode the control flow used by `core.c` and other modules. `ath12k_base` is allocated first and owns shared SoC state, workqueues, CE/HAL/HTC/DP pointers, firmware/QMI state, pdev arrays, recovery work, and group membership. `ath12k_hw_group` collects one or more bases for shared mac80211 registration and MLO. `ath12k_hw` owns one mac80211 `ieee80211_hw` and a flexible array of radios. `ath12k` tracks per-radio runtime state, queues, completions, capabilities, scan/regulatory state, debug state, and thermal state.

## Dependencies

The header includes many ath12k subsystem headers and kernel headers. It depends on mac80211 private data sizing, firmware APIs, DMI/OF reserved memory, panic notifiers, rhashtable, WMI/HTC/HAL/DP/QMI definitions, and debugfs/coredump conditional declarations. Because most ath12k files include `core.h`, changes here have broad compile impact.

## Integration Points

Every major ath12k subsystem uses this header to share state. CE uses `ath12k_base` and skb control blocks. DP uses pdev/base/group fields and statistics structures. MAC uses vif/station/radio structures and conversion helpers. WMI/QMI populate target capabilities, firmware stats, DB ring caps, memory mode, and board-data fields. Debugfs reads `struct ath12k_debug`. Coredump stores dump buffers in `ath12k_base`.

## Risks

This is a high-blast-radius header. Structure layout changes can affect mac80211 private data, flexible arrays, RCU-protected pointers, firmware ABI-adjacent data, and memory footprint. Several fields have explicit lock expectations, such as `base_lock`, `data_lock`, `hw_mutex`, group mutex, wiphy mutex, and RCU. Inline helpers assume valid lifecycle state; for example `ath12k_ab_to_dp()` intentionally omits a NULL check. The vif structure contains a FIXME about copying `struct ieee80211_chanctx_conf` with a flexible array, marking a known maintenance risk.

## Test and Build Signals

Compile coverage across the whole driver is the primary signal for this header. Runtime validation should include mac80211 registration, station/vif add/remove, MLO setup, scan/regulatory flows, CE/DP traffic, debugfs stats, recovery, and teardown. Static analysis should focus on lock annotations, RCU dereference patterns, flexible array sizing, and private-data casts.
