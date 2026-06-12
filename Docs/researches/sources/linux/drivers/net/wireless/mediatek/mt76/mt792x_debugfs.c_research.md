# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_debugfs.c

## Purpose
This file implements shared MT792x debugfs show/set helpers for TX aggregation statistics, hardware queue state, host queue state, power-management statistics, and PM idle timeout.

## Important APIs/Data Structures
Exports include `mt792x_tx_stats_show()`, `mt792x_queues_acq()`, `mt792x_queues_read()`, `mt792x_pm_stats()`, `mt792x_pm_idle_timeout_set()`, and `mt792x_pm_idle_timeout_get()`. It reads `mt792x_phy.mib`, `mt76_phy.aggr_stats`, mt76 queue structures, and `mt76_connac_pm.stats`.

## Control Flow
TX stats acquire the MT792x mutex, update MIB counters, read AMPDU range registers, print aggregation buckets and AMSDU pack counts, then release. AC queue inspection walks four access categories, finds non-empty PLE queues, selects each queue through control registers, and accumulates queued lengths. Host queue read prints TX/MCU ring queue counters. PM stats compute awake/doze totals using current jiffies and PM state. Idle timeout setters convert between milliseconds and jiffies.

## Dependencies
It depends on debugfs/seq_file consumers, MT792x register definitions, shared MAC MIB update logic, mt76 queue state, and mt76 connac PM accounting.

## Integration Points
Chip-specific debugfs setup can install these functions as file operations. The data complements ethtool stats and helps inspect WFDMA/PLE behavior during runtime debugging.

## Risks
Register reads require the device to be accessible; callers should use these while the device is initialized and not removed. Queue inspection depends on hardware register semantics. PM time accounting can be misleading if wake/doze timestamps are not maintained by ownership transitions.

## Test/Build Signals
Build validates exported symbol users. Runtime signals include readable debugfs files, sane queue counters under traffic, changing PM idle timeout values, and no lockdep/register-access issues while reading stats.
