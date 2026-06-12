# Research: sources/llvm-project/bolt/test/runtime/AArch64/pacret-synchronous-unwind.cpp

## Purpose
This test demonstrates that BOLT's PointerAuthCFIAnalyzer ignores functions that only have synchronous unwind tables and emits an explanatory warning.

## Important APIs and Data Structures
The source uses `foo()` throwing a C++ exception and `main()` catching it. The important compile flag is `-fno-asynchronous-unwind-tables`, which creates unsupported CFI conditions for the analyzer.

## Control Flow
The test builds a PACRET binary without asynchronous unwind tables, runs BOLT, and FileChecks the analyzer summary and warning text.

## Dependencies
It depends on AArch64 PACRET compilation, C++ exception metadata, BOLT PointerAuthCFIAnalyzer, and FileCheck.

## Integration Points
It integrates analyzer diagnostics with build-mode limitations, helping users understand when PACRET CFI analysis is intentionally incomplete.

## Risks
The warning text and ignored-function count are format-sensitive. Platform-dependent CFI counts are handled with regexes.

## Test/Build Signals
Signals are `PointerAuthCFIAnalyzer ran on ... Ignored ... because of CFI inconsistencies` followed by the asynchronous-unwind warning.
