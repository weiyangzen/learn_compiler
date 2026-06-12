# Research: sources/linux/include/linux/badblocks.h

## Purpose
This header defines a compact bad-block extent table used by storage and memory subsystems to track sectors known to be unreliable and whether those reports have been acknowledged.

## Important APIs/Data Structures
The `BB_*` macros pack and unpack offset, length, and acknowledgement state into a 64-bit entry. `struct badblocks` owns the sorted page-sized table, count, shift, changed flag, range metadata, and seqlock. `struct badblocks_context` captures a user-supplied bad-block extent. APIs include `badblocks_check()`, `badblocks_set()`, `badblocks_clear()`, `ack_all_badblocks()`, sysfs-style `show/store`, init/exit, and devm init/exit helpers.

## Control Flow
Callers initialize a `badblocks` instance, then set, clear, acknowledge, or query extents. Inline helpers expose full/empty state and dirty-change tracking. Managed instances verify that `devm_exit_badblocks()` is called for the associated device.

## Dependencies
It depends on seqlocks, device warnings, kernel helpers, sectors, and page sizing.

## Integration Points
MD, persistent memory, block devices, and sysfs health reporting can use this table to block or surface I/O to damaged sectors.

## Risks
Risks include table overflow at `MAX_BADBLOCKS`, incorrect shift conversion, races with readers if seqlock use is wrong, and losing unacknowledged state.

## Test/Build Signals
Tests should cover setting overlapping extents, clearing partial ranges, ack transitions, disabled negative-shift instances, and sysfs parse/show round trips.
