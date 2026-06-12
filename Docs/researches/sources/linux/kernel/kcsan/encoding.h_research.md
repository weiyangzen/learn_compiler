# Research: sources/linux/kernel/kcsan/encoding.h

## Purpose
`kcsan/encoding.h` defines KCSAN watchpoint encoding, slot selection, and access-range matching.

## Important APIs/Data Structures
- `SLOT_RANGE` is one page; watchpoint slots are page-derived.
- `INVALID_WATCHPOINT` and `CONSUMED_WATCHPOINT` are reserved encoded states.
- `MAX_ENCODABLE_SIZE` is the maximum access size KCSAN will encode for a watchpoint.
- `WATCHPOINT_WRITE_MASK`, `WATCHPOINT_SIZE_MASK`, and `WATCHPOINT_ADDR_MASK` divide one machine word into write, size, and masked-address fields.
- `check_encodable()`, `encode_watchpoint()`, `decode_watchpoint()`, `watchpoint_slot()`, and `matching_access()` are the core inline helpers.

## Control Flow
Callers first validate an address and size with `check_encodable()`. A watchpoint is encoded by packing write status, size, and masked address into a `long`. Fast-path scans decode candidate words, ignore invalid/consumed states, and call `matching_access()` to detect overlapping byte ranges.

## Dependencies
- `linux/bits.h`, `linux/log2.h`, `linux/mm.h`, and `kcsan.h`.
- `CONFIG_KCSAN_NUM_WATCHPOINTS`, `KCSAN_CHECK_ADJACENT`, and machine word width.

## Integration Points
- `core.c` uses these helpers for watchpoint table insertion, lookup, and false-positive-prone masked matching.
- `report.c` repeats full address matching after encoded matching to filter encoding collisions.
- `selftest.c` validates encode/decode and range-overlap behavior.

## Risks
- Address encoding discards high bits, so masked collisions are possible by design.
- `matching_access()` assumes nonzero sizes for real checks; zero-sized access handling is enforced in `core.c`.
- Changes to `KCSAN_CHECK_ADJACENT` or `MAX_ENCODABLE_SIZE` affect both capacity and false-negative behavior.
- Null-page addresses are rejected to avoid KCSAN crashing on null dereferences.

## Test/Build Signals
- Static assertions validate mask partitioning.
- Boot selftest runs randomized encode/decode checks and fixed matching cases.
- Build-time `BUILD_BUG_ON()` checks in `core.c` validate adjacent-slot indexing against this encoding model.
