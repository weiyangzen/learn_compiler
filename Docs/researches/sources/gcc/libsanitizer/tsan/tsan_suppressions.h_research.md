# Research: sources/gcc/libsanitizer/tsan/tsan_suppressions.h

## Purpose
Declares ThreadSanitizer suppression categories and the APIs used to initialize, query, and print suppression state.

## Important APIs/Data Structures
- Key macros/constants: `TSAN_SUPPRESSIONS_H`.

## Control Flow
The header itself is declarative: it publishes the string constants that must stay aligned with suppression files and the overloads used to match either report stacks or report locations.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_suppressions.h"`, `"tsan_report.h"`. Important compile/runtime gates: `TSAN_SUPPRESSIONS_H`.

## Integration Points
It links `tsan_rtl_report.cpp` with `tsan_suppressions.cpp` and with the shared `sanitizer_suppressions` machinery. The string constants are also effectively part of the external suppression-file contract.

## Risks
Changing a constant here is a compatibility break for suppression files and any tests that rely on those category names. The overload split also matters because stack and data suppressions are evaluated on different evidence objects.

## Test/Build Signals
The main build signal is that all report code still compiles against these declarations. Runtime validation comes from suppression-file parsing and per-category suppression tests.
