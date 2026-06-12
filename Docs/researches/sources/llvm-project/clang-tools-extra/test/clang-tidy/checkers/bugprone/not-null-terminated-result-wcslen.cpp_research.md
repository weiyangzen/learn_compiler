# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-wcslen.cpp

## Purpose
This C++ test is the wide-character counterpart for `bugprone-not-null-terminated-result`, covering `wcslen()`-based search, move, comparison, and transform calls.

## Important APIs and Data Structures
Important APIs include `wmemchr`, `wcschr`, `wmemmove`, `wmemmove_s`, `wcsncmp`, `wcsxfrm`, and `wcslen`. The data structures are `wchar_t` destination arrays and wide string literals.

## Control Flow
The file alternates bad and good examples. Bad calls omit the wide null terminator or compare one element too many; fixes switch to `wcschr`, add `+ 1`, remove `+ 1`, or grow arrays.

## Dependencies
It depends on `not-null-terminated-result-cxx.h`, C++11-or-later mode, and Annex K macro definitions.

## Integration Points
It integrates the checker's narrow-string logic with wide-character APIs and literal spelling such as `L'\0'` and `L"..."`.

## Risks
Risks include accidentally using byte counts rather than element counts and generating narrow-character fixes for wide-character calls.

## Test/Build Signals
Signals are expected wide-API diagnostics and fixes using `wcschr`, `wmemmove_s`, `wcsncmp`, and `wcsxfrm` forms.
