# Research: sources/linux/arch/s390/appldata/appldata_net_sum.c

## Purpose
This module collects aggregate network-device statistics for the s390 appldata monitor stream.

## Important APIs/Data Structures
The wire-format record is `struct appldata_net_sum_data`, containing timestamps, sync counters, interface count, and aggregate rx/tx packet, byte, error, drop, and collision counters. The module integrates through its static `struct appldata_ops ops`.

## Control Flow
`appldata_net_init()` allocates the record buffer and registers the collector. During timer-driven collection, `appldata_get_net_sum_data()` increments `sync_count_1`, walks all network devices in `init_net` under `rcu_read_lock()`, fetches per-device stats via `dev_get_stats()`, accumulates totals, stores the interface count, timestamps the record, and increments `sync_count_2`. Exit unregisters and frees the record.

## Dependencies
It depends on the appldata base APIs, netdevice statistics, network namespace state, and RCU-protected device iteration.

## Integration Points
The module contributes `APPLDATA_RECORD_NET_SUM_ID` records to the shared appldata framework and is enabled by `CONFIG_APPLDATA_NET_SUM`.

## Risks
Like the other appldata record modules, its binary layout is externally consumed. The aggregation is intentionally total-only and uses live device stats under RCU, so consumers should rely on the sync counters to detect if an update raced with record reading.

## Test/Build Signals
Signals include successful registration, the appldata control node for `net_sum`, and sensible aggregate counter movement on a running system with network traffic.
