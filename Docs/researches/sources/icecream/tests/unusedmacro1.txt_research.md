# Research: sources/icecream/tests/unusedmacro1.txt

## Purpose
This text file is an expected-stderr baseline for one formatting variant of the `unusedmacro.cpp` warning. It captures the compact two-line form without a caret indicator.

## Important APIs/Data Structures
- Literal diagnostic text:
  source location `unusedmacro.cpp:1:0`
  warning class `[-Wunused-macros]`
  echoed source line `#define FOO bar`

## Control Flow
There is no executable control flow. The file serves as comparison data for test harness diff checks.

## Dependencies
- Depends conceptually on `unusedmacro.cpp` and on compiler output that matches this exact formatting style.
- Likely consumed by shell `diff` logic in the broader test harness.

## Integration Points
- One member of a family of golden files alongside `unusedmacro2.txt` and `unusedmacro3.txt`, allowing the test suite to accept multiple legitimate compiler presentations of the same warning.
- Useful when a harness needs to compare stderr verbatim rather than pattern-match.

## Risks
- Verbatim stderr baselines are brittle across compiler releases, localization, and whitespace changes.
- The file encodes only one acceptable representation, so selection logic elsewhere must choose the correct baseline.

## Test/Build Signals
- A match against this file indicates the compiler emitted the warning in the legacy `line:column` format without a caret line.
- A diff against this file may indicate either a real regression or merely a compiler formatting variation.
