# Research: sources/linux/tools/include/linux/ctype.h

## Purpose
Provides kernel-style character classification and case conversion macros independent of libc EOF behavior.

## Important APIs/data structures
Character class masks `_U` through `_SP`, external `_ctype[]`, macros `isalnum`, `isalpha`, `isspace`, `isxdigit`, `isdigit`, `tolower`, `toupper`, `_tolower`, and `isodigit`.

## Control flow
Most classifiers index `_ctype[(unsigned char)c]` and test mask bits. `isdigit` uses a compiler builtin when available, otherwise a range check. Case conversion tests class before offsetting ASCII letters.

## Dependencies
Includes `linux/compiler.h` for `__has_builtin` availability through compiler types; requires `_ctype` definition at link time.

## Integration points
Used by parsers in tools code that expect kernel ctype semantics.

## Risks
Unlike libc, EOF is not specially handled. The external `_ctype` table must be provided by linked code.

## Test/build signals
Unit tests should cover ASCII classes, NUL handling for `isspace`, case conversion, and octal digit boundaries.
