# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_suppressions.cpp

## Purpose
This file implements NSan warning suppression parsing and lookup.

## Important APIs/Data Structures
It defines weak `__nsan_default_suppressions`, suppression type strings `fcmp` and `consistency`, an aligned placeholder for `SuppressionContext`, and the static suppression type array whose order must match `CheckKind`.

## Control Flow
`InitializeSuppressions` constructs the suppression context, parses the file named by `flags().suppressions`, and parses weak default suppressions. Lookup first attempts to match a program counter's module name, then symbolizes the PC and attempts function/file matches for each frame. `GetSuppressionForStack` walks stack PCs and returns the first matching suppression.

## Dependencies
The file depends on NSan flags, sanitizer placement new, stacktrace, symbolizer, and suppression infrastructure.

## Integration Points
`__nsan_init` initializes suppressions after flags. `checkFT` and fcmp diagnostic paths in `nsan.cpp` call `GetSuppressionForStack` before emitting warnings or deciding resume behavior.

## Risks
Symbolization may be unavailable or expensive. Suppression matching depends on accurate previous-instruction PC adjustment and symbolizer output. The implementation assumes `frames` is non-null before `ClearAll`, so symbolizer behavior is part of the implicit contract.

## Test/Build Signals
Runtime tests should exercise suppressions by module, function, and file for both `fcmp` and `consistency` types, including default suppressions and `NSAN_OPTIONS=suppressions=...`.
