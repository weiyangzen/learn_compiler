# Research: sources/llvm-project/libc/src/wctype/iswdigit.cpp

## Purpose
Implements `iswdigit`, the wide-character `decimal digit` classifier.

## Important APIs/Data Structures
Primary callable(s): `int iswdigit(wint_t c)`.

## Control Flow
Casts the incoming `wint_t` to `wchar_t` and delegates to `internal::isdigit` from `src/__support/wctype_utils.h`; the returned integer is the public classification result.

## Dependencies
Includes: `src/wctype/iswdigit.h`, `src/__support/common.h`, `src/__support/wctype_utils.h`, `hdr/types/wint_t.h`.

## Integration Points
Paired with `sources/llvm-project/libc/src/wctype/iswdigit.h` and registered by `src/wctype/CMakeLists.txt` as a wide ctype entrypoint.

## Risks
The classifier inherits locale/range behavior from the internal support routine. Casting from wint_t to wchar_t is the main semantic choke point for out-of-range values.

## Test/Build Signals
Build signal is the wctype entrypoint target; runtime signals are classification tests for ASCII ranges, boundaries, and nonmatching wide values.
