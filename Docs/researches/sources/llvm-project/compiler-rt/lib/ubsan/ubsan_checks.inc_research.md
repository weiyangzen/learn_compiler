# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_checks.inc

## Purpose
This include file lists UBSan error checks and their report-summary and sanitizer-flag names.

## Important APIs/data structures
It requires `UBSAN_CHECK(Name, SummaryKind, FSanitizeFlagName)` and enumerates checks such as null use, pointer overflow, alignment, integer overflow, divide by zero, invalid builtin, truncation, shift, bounds, unreachable, VLA, bool/enum load, function mismatch, nonnull violations, vptr mismatch, and CFI bad type.

## Control flow
Consumers define `UBSAN_CHECK` differently to generate enum cases, string conversion switches, suppression type lists, and flag-name mappings.

## Dependencies
It depends on macro inclusion from UBSan headers and implementation files. It is not standalone.

## Integration points
`ubsan_diag.cpp` uses this file to convert `ErrorType` to summary and suppression flag names. Build and handler code use the same list to keep runtime error categories synchronized.

## Risks
Adding a check requires all macro consumers to support it. Summary and flag names are user-visible in diagnostics and suppressions, so accidental changes break tests and user configs.

## Test/build signals
Compilation catches missing `UBSAN_CHECK`. UBSan diagnostics and suppression tests validate the strings generated from this list.
