# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/fdata-escape-chars.txt

## Purpose
This profile-input fixture contains pre-aggregated profile directives that reference symbols with spaces and backslashes.

## Important APIs and Data Structures
The important records are `# PREAGR:` lines using `#symbol#` placeholders for `main`, `static symb backslash\`, `symb whitespace`, and `symb backslash\`.

## Control Flow
Parent tests run `link_fdata` with custom prefix `PREAGR`, converting placeholders into addresses before feeding the result to `perf2bolt -pa`.

## Dependencies
It depends on `link_fdata.py`, the renamed symbols from the companion syms file, and BOLT/perf2bolt profile syntax.

## Integration Points
It integrates escaping behavior across link_fdata, perf2bolt pre-aggregation, and BOLT profile consumption.

## Risks
Whitespace and trailing backslashes are easy to parse incorrectly; this file intentionally stresses those cases.

## Test/Build Signals
Signals are parent FileCheck matches for correctly escaped preaggregated fdata lines and expected execution counts.
