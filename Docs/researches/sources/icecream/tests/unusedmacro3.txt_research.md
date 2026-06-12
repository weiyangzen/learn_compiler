# Research: sources/icecream/tests/unusedmacro3.txt

## Purpose
This file captures a newer, pipe-formatted diagnostic baseline for the unused-macro warning emitted from `unusedmacro.cpp`.

## Important APIs/Data Structures
- Structured warning text using modern GCC/Clang style:
  `unusedmacro.cpp:1: warning: macro "FOO" is not used [-Wunused-macros]`
  numbered source line `1 | #define FOO bar`
  continuation gutter `|`

## Control Flow
None. The file is passive golden output for stderr comparison.

## Dependencies
- Semantically depends on `unusedmacro.cpp` and a compiler version that emits numbered source excerpts instead of the older caret-only format.
- Used by external comparison logic in the test harness.

## Integration Points
- Provides forward compatibility for the unused-macro test by tolerating a third output style without relaxing the underlying expectation.
- Works as one option in a small matrix of accepted warning snapshots.

## Risks
- Like the other golden files, it is tightly coupled to exact compiler formatting.
- Because it omits a caret line, it cannot represent all modern diagnostic variants; selection still has to be version-aware.

## Test/Build Signals
- A successful diff match indicates the warning appeared in a numbered, pipe-delimited format.
- A mismatch can mean either unsupported compiler output evolution or a true semantic change in emitted diagnostics.
