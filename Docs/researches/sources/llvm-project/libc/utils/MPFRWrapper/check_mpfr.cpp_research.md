# Research: sources/llvm-project/libc/utils/MPFRWrapper/check_mpfr.cpp

## Purpose
- Provides a minimal compile/link probe for the external MPFR library.

## Important APIs/Data Structures
- Includes `<mpfr.h>` and exercises `mpfr_init`/`mpfr_clear`.

## Control Flow
- `main` initializes and clears one MPFR value, returning zero if the library is usable.

## Dependencies
- Includes: `<mpfr.h>`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- This only validates basic availability and does not prove operation-level correctness.

## Test/Build Signals
- Source length: 8 lines.
