# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_mac.c

## Purpose
This file implements shared MT792x MAC maintenance: periodic MIB/survey updates, timing programming, RX WCID lookup, association RSSI capture, channel accounting, reset scheduling, band initialization, and PM wake/sleep work.

## Important APIs/Data Structures
Important exports include `mt792x_mac_work()`, `mt792x_mac_set_timeing()`, `mt792x_mac_update_mib_stats()`, `mt792x_rx_get_wcid()`, `mt792x_mac_assoc_rssi()`, `mt792x_mac_reset_counters()`, `mt792x_update_channel()`, `mt792x_reset()`, `mt792x_mac_init_band()`, `mt792x_pm_wake_work()`, and `mt792x_pm_power_save_work()`. It operates on `mt792x_phy`, `mt792x_dev`, `mt76_mib_stats`, `mt76_channel_state`, WCIDs, and PM state.

## Control Flow
The MAC work item updates survey data every tick and MIB stats every second tick, checks TX status, and reschedules itself. Timing setup temporarily disables TX/RX arbitration, writes CCK/OFDM timeout and IFS registers based on coverage class/slottime/band, sets CF-end rate, and reenables arbitration. MIB update accumulates hardware counters into software stats. Channel update wakes the device, reads airtime/busy counters, updates noise and channel state, resets OBSS airtime, then schedules power save. PM wake work takes driver ownership, schedules RX NAPI or SDIO TX/RX worker, dequeues PM skbs, restarts MAC work, wakes queues, and notifies waiters. Power-save work defers sleep while scanning, firmware assert, mutex-held register access, or recent activity is active; otherwise it gives ownership to firmware and cancels MAC work.

## Dependencies
It depends on MT792x register definitions, mt76 survey/MIB/PM helpers, mac80211 interface iteration, and shared reset work scheduling.

## Integration Points
Core mac80211 ops and DMA/PM paths call these helpers. Chip-specific MAC init invokes `mt792x_mac_init_band()`, and PM work items are initialized in device registration code outside this file.

## Risks
Hardware counters are accumulated, so missed resets or repeated reads can skew stats. Timing changes while running require arbitration disable/enable ordering. PM sleep is intentionally avoided while the mt76 mutex is held to protect register accesses; changing that can introduce races.

## Test/Build Signals
Runtime signals include periodic stats updates, valid channel survey values, correct RSSI update on auth/assoc responses, stable PM wake/sleep transitions, and reset work scheduled only after hardware init and outside suspend/full-reset states.
