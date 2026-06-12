# Research: sources/linux/lib/rcuref.c

## Purpose
This file implements slow paths for `rcuref`, a scalable reference count scheme for RCU-managed objects. The design optimizes contended get/put fast paths by allowing unconditional atomic add/subtract and repairing saturated or dead-zone states in slow paths.

## Important APIs/Data Structures
The exported APIs are `rcuref_get_slowpath(rcuref_t *ref)` and `rcuref_put_slowpath(rcuref_t *ref, unsigned int cnt)`. The counter space is partitioned into valid references, saturation zone, released/dead zone, and no-reference marker values such as `RCUREF_ONEREF`, `RCUREF_MAXREF`, `RCUREF_SATURATED`, `RCUREF_NOREF`, `RCUREF_DEAD`, and `RCUREF_RELEASED`.

## Control Flow
`rcuref_get_slowpath()` reads the counter after a failed fast-path get. If the value is in the released/dead zone, it resets the counter to `RCUREF_DEAD` and returns false. If it is above the max valid reference value, it warns once, restores `RCUREF_SATURATED`, and returns true to indicate the object is leaked but still not freed. `rcuref_put_slowpath()` first handles the last-reference `RCUREF_NOREF` case by trying to transition to `RCUREF_DEAD`; success gives the caller permission to schedule destruction. It warns and restores dead state for imbalanced puts, and restores saturated state for saturated counters.

## Dependencies
The implementation depends on atomic operations, release/acquire ordering helpers, warning infrastructure, and the RCU lifetime rules described in the file header. The fast-path inline operations live in headers outside this source file.

## Integration Points
Callers use `rcuref` for objects that remain discoverable under RCU while final destruction is being scheduled. A successful final put must be paired with RCU-safe removal and deallocation, such as removing the object from publication and freeing after a grace period.

## Risks
The scheme is valid only for explicitly RCU-managed lifetimes; using it for non-RCU objects can permit use-after-free races. Put-side destruction must run with preemption disabled as required by the design notes, so wrapper usage matters. Saturation deliberately leaks memory to avoid wraparound, so repeated saturation warnings indicate a severe lifecycle bug.

## Test/Build Signals
There is no standalone test in this work item. Build coverage comes from exported symbols and header inlines. Runtime signals include `WARN_ONCE()` messages for saturation and imbalanced put operations.

