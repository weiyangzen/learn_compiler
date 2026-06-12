# Research: sources/linux/include/net/netdev_queues.h

## Purpose
This header defines queue configuration, queue statistics, and helper macros for stopping, waking, and accounting netdev TX queues safely.

## Important APIs and Data Structures
Important types are `netdev_config`, `netdev_queue_config`, RX/TX queue stats structs, `netdev_stat_ops`, and `netdev_queue_mgmt_ops` for queue memory/start/stop. It declares queue stats summing and queue configuration helpers, queue create/lease/busy checks, and DMA-device lookup. Macros such as `netif_txq_try_stop()`, `netif_txq_maybe_stop()`, `netif_txq_completed_wake()`, and subqueue variants implement descriptor-aware stop/wake logic.

## Control Flow
Drivers report queue counts/configuration, send packets until descriptor space crosses stop thresholds, stop the queue with memory barriers, recheck availability, and wake queues after completions once start thresholds are met. Stats ops aggregate per-queue packet/byte/drop counters. Queue management ops let core code allocate and start/stop queue resources where supported.

## Dependencies
It depends on `net_device`, `netdev_queue`, queue stop/wake primitives, memory barriers, DMA device selection, and driver-supplied descriptor availability callbacks.

## Integration Points
It integrates NIC drivers with the core netdev queue model, BQL-like accounting, multiqueue setup, queue leasing, and netlink/stat reporting.

## Risks
The stop/wake macros are concurrency-sensitive: descriptor callbacks must be side-effect aware, thresholds must be valid, and drivers must call completion accounting with accurate packet/byte values. Incorrect barriers can leave queues stopped despite available descriptors.

## Test and Build Signals
Build signals include multiqueue network driver builds. Runtime signals include no TX timeout under load, accurate queue stats, correct stop/wake transitions, successful queue configuration, and valid DMA-device selection per queue.
