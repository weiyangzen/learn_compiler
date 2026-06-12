# Research: sources/gcc/libsanitizer/ubsan/ubsan_checks.inc

## Purpose
Defines the master list of UBSan error categories and their mapping to user-facing summary names and `-fsanitize=` flag names.

## Important APIs/Data Structures
- Build/feature gates: `UBSAN_CHECK`.

## Control Flow
There is no runtime logic here; it is an X-macro table consumed by multiple translation units to keep enums, summaries, suppressions, and flag-name mappings synchronized.

## Dependencies
Important compile/runtime gates: `UBSAN_CHECK`.

## Integration Points
It is included by `ubsan_diag.h`, `ubsan_diag.cpp`, and suppression logic, among others. The table is effectively part of the ABI between compiler-emitted checks and runtime diagnostics.

## Risks
Changing one entry affects enum values, summaries, suppression categories, and printed error kinds across the runtime. The benefit of the X-macro approach is consistency, but any mistaken row propagates everywhere.

## Test/Build Signals
The build signal is broad inclusion success across multiple units. Runtime signals show up in summary text, suppression matching, and which `-fsanitize=` name gets attached to each report.
