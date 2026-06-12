# Research: sources/linux/include/linux/if_eql.h

## Purpose
This header defines private kernel structures for the legacy EQL equalizer load-balancer for serial network interfaces. It complements the UAPI EQL controls with in-kernel queue and slave bookkeeping.

## Important APIs/Data Structures
`slave_t` tracks one slave netdevice, list linkage, device reference tracking, priority weights, and queued byte accounting. `slave_queue_t` owns a spinlock, the list of all slaves, a count, and the master netdevice. `equalizer_t` combines the slave queue with minimum/maximum slave counts and a timer.

## Control Flow
No functions are declared here. The intended control flow is that EQL driver code mutates `slave_queue_t` under its spinlock, updates per-slave priority/queue accounting during transmit scheduling, and uses the timer to rebalance or maintain state.

## Dependencies
It includes timer, spinlock, netdevice reference tracker, and `uapi/linux/if_eql.h`.

## Integration Points
The EQL driver uses these structs as its private data model behind user-visible EQL configuration. Netdevice lifetime is integrated through `netdevice_tracker` fields.

## Risks
Because these are mutable driver internals, locking and device reference handling are the primary hazards. Priority fields use `long`, so assumptions about units and overflow must be kept consistent with the driver.

## Test/Build Signals
Compile coverage comes from the EQL driver configuration. Useful runtime signals are slave add/remove operations, transmit distribution, timer behavior, and lockdep checks around queue mutations.
