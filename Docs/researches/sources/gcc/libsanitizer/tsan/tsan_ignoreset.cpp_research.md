# Research: sources/gcc/libsanitizer/tsan/tsan_ignoreset.cpp

## Purpose
Implements a tiny fixed-capacity set of stack IDs representing ignore-enabled stacks in TSan.

## Important APIs/Data Structures
- `IgnoreSet::kMaxSize`
- `IgnoreSet::IgnoreSet()`
- `IgnoreSet::Add(StackID)`
- `IgnoreSet::At(uptr) const`

## Control Flow
`Add` stops once the fixed capacity is full, deduplicates linear scans, and appends new stack IDs otherwise. `At` validates bounds and returns the stored entry.

## Dependencies
Depends on the `IgnoreSet` declaration and TSan base types from the companion header.

## Integration Points
Used by report-suppression or ignore-tracking logic that needs to remember a small number of stack origins where ignores were active.

## Risks
Capacity is capped at 16 and overflow is silently ignored, so pathological cases may lose ignore provenance. The implementation is intentionally simple and linear.

## Test/Build Signals
Signals are indirect through ignore-related runtime behavior and any report formatting that surfaces ignored stack origins. The explicit `CHECK` in `At` provides a debug-time guard.
