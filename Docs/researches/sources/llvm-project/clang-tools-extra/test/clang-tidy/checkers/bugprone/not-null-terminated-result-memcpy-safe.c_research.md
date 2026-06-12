# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-memcpy-safe.c

## Purpose
This C test validates safe-function fix-it generation for `bugprone-not-null-terminated-result` on narrow-character `memcpy` and `memcpy_s` calls.

## Important APIs and Data Structures
Important APIs are `memcpy`, `memcpy_s`, `strlen`, `strcpy_s`, and `strncpy_s`. The main data structures are fixed `char` and `unsigned char` destination arrays plus pointer destinations.

## Control Flow
The file groups cases by destination array and length for both copy APIs. Bad full-length copies are rewritten to `strcpy_s`; bad partial copies are rewritten to `strncpy_s`; undersized arrays are enlarged to include the terminator.

## Dependencies
It depends on `not-null-terminated-result-c.h` and explicit `__STDC_LIB_EXT1__`/`__STDC_WANT_LIB_EXT1__` macros.

## Integration Points
It integrates Annex K availability detection with fix-it selection in C mode.

## Risks
Risks include wrong safe-call arity in C, missing casts for `unsigned char` destinations, and inconsistent array-size propagation into the replacement call.

## Test/Build Signals
Signals are warnings on bad `memcpy`/`memcpy_s` examples and fixes that add one destination slot and use the expected `_s` API.
