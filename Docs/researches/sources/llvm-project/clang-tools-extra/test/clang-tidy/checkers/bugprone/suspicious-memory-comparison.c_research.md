# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-memory-comparison.c

## Purpose
This C fixture validates `bugprone-suspicious-memory-comparison` for C records passed to `memcmp`. It checks warnings when comparing entire structs or unions that may contain padding bytes.

## Important APIs/Data Structures
The file declares C `memcmp` and records such as `S`, packed `Packed_S`, `S2`, `NoPadding`, `TrailingPadding`, `TrailingPadding2`, `InnerPadding`, and multiple bit-field structures. It also covers float objects, arrays, predeclared types, unknown counts, and explicit void casts.

## Control Flow
Small test functions call `memcmp` with object addresses and `sizeof` or arithmetic byte counts. Expected diagnostics mark unsafe full-object comparisons, float representation comparisons, array element object comparisons, and bit-field padding; no-warning cases document packed/no-padding records, partial comparisons, unknown count values, and explicit casts.

## Dependencies
The fixture depends on `%check_clang_tidy` and C target layout information supplied by clang. No system library implementation is needed.

## Integration Points
It exercises C AST record-layout analysis, global `memcmp` matching, `sizeof` argument correlation, and padding detection separate from C++ class features.

## Risks
Padding decisions are target-sensitive and can vary with language extensions. The checker must also avoid warning for partial comparisons or buffers where the compared byte count is not the full padded object.

## Test/Build Signals
Passing means C struct/union padding warnings and no-warning cases match FileCheck expectations.
