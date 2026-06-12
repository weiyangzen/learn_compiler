# Research: sources/libunwind/src/tilegx/Lget_proc_info.c

## Purpose
This local-only translation unit repackages `Gget_proc_info.c` for `tilegx` by forcing `UNW_LOCAL_ONLY` and compiling the generic architecture logic into the local ABI variant.

## Important APIs/Data Structures
Direct includes: `libunwind.h`, and `Gget_proc_info.c`. Notable macros: `UNW_LOCAL_ONLY`.

## Control Flow
Compile-time control flow is the whole point here: the file defines `UNW_LOCAL_ONLY`, includes `<libunwind.h>`, and then textual-includes the generic `G*.c` implementation when remote-only mode is not active.

## Dependencies
Source-level dependencies are `libunwind.h`, and `Gget_proc_info.c`.

## Integration Points
It integrates by making `Gget_proc_info.c` participate in local-only builds for this target. Build flags select whether the translation unit participates in local-only or full local/remote builds.

## Risks
Because the implementation is textually included, mismatched preprocessor flags can silently change symbol coverage.

## Test/Build Signals
Conditional compilation around `UNW_LOCAL_ONLY` indicates this file is exercised through local-backend build variants.
