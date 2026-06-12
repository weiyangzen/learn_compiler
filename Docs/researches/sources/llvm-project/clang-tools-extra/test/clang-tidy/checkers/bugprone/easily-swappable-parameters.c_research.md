# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters.c

## Purpose
This is the main C-mode regression test for `bugprone-easily-swappable-parameters`.

## Important APIs/Data Structures
The file defines C bool macros, typedefs, struct tags, anonymous structs, K&R-style functions, macro-generated type names, and functions with pointers, restricted pointers, tagged types, bool-like names, and macro-expanded parameter types.

## Control Flow
Functions are independent checker fixtures. Some calls to variadic declarations are present to prove call-site modeling is intentionally not attempted.

## Dependencies
It uses `%check_clang_tidy` in C99/C11/C17 and C23-or-later modes with a config that ignores selected bool-like and struct type spellings.

## Integration Points
It exercises C-specific type printing, restrict qualifiers, tag names, anonymous structs, K&R syntax before C23, macro expansion notes, ignored as-written type names, and distinction between macro spelling and expanded type.

## Risks
C23 changes around old-style declarations make standard-version suffixes important. Macro-generated type spellings can easily shift source locations and expected notes.

## Test/Build Signals
Two `RUN` lines cover pre-C23 and C23-or-later. Warnings are expected for ordinary duplicate types, pointer/restrict/tag duplicates, selected bool spellings, and macro-generated type names not covered by ignore options.
