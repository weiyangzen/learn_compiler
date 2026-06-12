# Research: sources/linux/block/badblocks.c

## Purpose
This file implements the block layer's bad-range tracking table. It lets callers mark, clear, query, acknowledge, and expose bad sector ranges while compacting adjacent entries and preserving an acknowledged versus unacknowledged distinction.

## Important APIs/Data Structures
- Exported API: `badblocks_check`, `badblocks_set`, `badblocks_clear`, `ack_all_badblocks`, `badblocks_show`, `badblocks_store`, `badblocks_init`, `devm_init_badblocks`, and `badblocks_exit`.
- Core state lives in `struct badblocks`, especially `page` (the packed table), `count`, `shift`, `lock`, `changed`, and `unacked_exist`.
- Internal helpers operate on packed 64-bit entries through macros like `BB_OFFSET`, `BB_LEN`, `BB_END`, `BB_ACK`, and `BB_MAKE` from `<linux/badblocks.h>`.
- `struct badblocks_context` carries the current target range and ack state during set/clear/check passes.

## Control Flow
- `_badblocks_set` is the main state machine. It rounds sector ranges by `shift`, takes the seqlock, repeatedly finds the predecessor entry with `prev_badblocks`, then decides among insert, front merge, combine, overwrite, or split-and-retry paths until the full range is consumed or the table fills.
- `_badblocks_clear` follows a similar loop, but clears overlapped regions, shrinks or deletes entries, and may split one entry into two via `front_splitting_clear` when clearing the middle of an existing bad range.
- `_badblocks_check` scans the same ordered table without mutation, recording whether overlaps are acknowledged or not and returning `-1`, `0`, or `1` accordingly.
- Public `badblocks_check` wraps the internal scanner in a seqlock retry loop; mutating operations take the write side directly.
- Sysfs helpers `badblocks_show` and `badblocks_store` provide textual enumeration and insertion.

## Dependencies
- Depends on `<linux/badblocks.h>` for the table format and on `seqlock` primitives for lockless reads with retry.
- Uses kernel allocation APIs (`kzalloc`, `devm_kzalloc`) and sysfs-style buffer formatting/parsing.
- The implementation assumes one page of storage for the packed table and uses `memmove` heavily to maintain sorted packed entries.

## Integration Points
- Exported symbols make this logic reusable by block drivers, RAID/MD-style metadata users, or other kernel code that wants to quarantine sectors instead of failing whole devices.
- `badblocks_show/store` are tailored for sysfs attribute plumbing elsewhere in the block stack.
- The `ack_all_badblocks` path is specifically intended for in-kernel metadata updates once bad ranges have been persisted.

## Risks
- The table management logic is intricate and highly stateful; off-by-one or ordering bugs would corrupt the bad-range map.
- Partial progress during `_badblocks_set` can still return failure if the full request could not be represented, so callers must treat `false` as potentially meaning partial mutation occurred earlier in the loop.
- Capacity is fixed by a page-sized table and `MAX_BADBLOCKS`, so fragmentation or repeated splits can exhaust space.
- Correctness depends on ranges remaining sorted and non-overlapping after every mutation.

## Test/Build Signals
- Build signals are the exported symbols and successful compilation against `<linux/badblocks.h>`.
- Useful runtime tests would cover merge, overwrite, split, full-table, shift-rounding, and sysfs parse/show scenarios.
- Seqlock retry logic and the ack/unack return values are especially important targets for concurrency and regression testing.
