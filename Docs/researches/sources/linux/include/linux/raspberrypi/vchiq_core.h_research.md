# Research: sources/linux/include/linux/raspberrypi/vchiq_core.h

## Purpose
This header defines the internal VCHIQ core protocol state, shared-memory slot layout, service model, bulk-transfer queues, remote events, debug hooks, and core/platform function prototypes.

## Important APIs/data structures
Macros define slot size, maximum message size, slot masks, bitset helpers, debug trace helpers, and invalid service handles. Enums describe connection states, service states, and bulk direction. Key structures are `vchiq_bulk`, `vchiq_bulk_queue`, `remote_event`, `vchiq_slot`, `vchiq_slot_info`, `vchiq_service`, `vchiq_service_quota`, `vchiq_shared_state`, `vchiq_slot_zero`, `vchiq_state`, `pagelist`, `vchiq_pagelist_info`, `bulk_waiter`, and `vchiq_config`. APIs include slot initialization, service add/open/close/remove, queueing, bulk prep/transfer, handle lookup, service refcounting, polling, debug dumps, platform state hooks, use/release signalling, config and service-option access.

## Control flow
Initialization creates slot-zero shared memory and per-side state. The slot handler, recycle thread, and sync thread process normal messages, recycled slots, and synchronous messages. Services transition through listen/open/close states, use slot quotas, queue messages, and perform bulk DMA via pagelists.

## Dependencies
It includes mutex, completion, DMA mapping, device printing, kthreads, krefs, RCU, seq files, spinlock types, wait queues, `vchiq.h`, and `vchiq_cfg.h`. Non-Raspberry Pi firmware builds stub `dsb()`.

## Integration points
This is the central integration point between public VCHIQ clients, ARM/platform management, shared memory with VideoCore, debugfs dumps, DMA/bulk mapping, and driver-core services.

## Risks
Shared-memory layout is protocol ABI. Slot ownership, quota counters, RCU-protected service pointers, and bulk queues require strict locking and lifetime rules. Synchronous slots are scarce and can deadlock if overused.

## Test/build signals
Signals include VCHIQ initialization, connect/disconnect transitions, service open/close races, message queue saturation, slot recycle behavior, synchronous message handling, bulk DMA transfer/abort, debug dump correctness, and builds on non-RPi test systems.
