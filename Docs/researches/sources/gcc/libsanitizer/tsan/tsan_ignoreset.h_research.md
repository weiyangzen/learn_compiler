# Research: sources/gcc/libsanitizer/tsan/tsan_ignoreset.h

## Purpose
Declares the fixed-size container that records stack traces where TSan ignores were enabled.

## Important APIs/Data Structures
- `class IgnoreSet`
- Methods: `Add`, `Reset`, `Size`, `At`
- Internal storage: `size_`, `stacks_[kMaxSize]`, `kMaxSize = 16`

## Control Flow
The API supports incremental accumulation, reset, and indexed retrieval of stored `StackID` values.

## Dependencies
Depends on `tsan_defs.h` for `StackID` and base types.

## Integration Points
Included anywhere TSan needs to preserve a compact list of ignore-origin stacks, likely for diagnostics or suppression bookkeeping.

## Risks
The fixed-capacity design keeps overhead low but can truncate data in large ignore-heavy paths.

## Test/Build Signals
Build integration is straightforward; behavioral coverage comes from ignore/suppression tests that indirectly exercise add/reset/read semantics.
