# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/implicit-bool-conversion-cxx98.cpp

## Purpose
This C++98 test verifies legacy null spelling in `readability-implicit-bool-conversion` fixes. It ensures pointer and pointer-to-member conversions use `0` rather than `nullptr`.

## Important APIs/Data Structures
Fixtures include template `functionTaking`, `Struct` with member `member`, raw pointer variables initialized with `NULL`, and member pointer variables.

## Control Flow
`useOldNullMacroInReplacements` tests pointer-to-bool and negated member-pointer-to-bool conversions. `fixFalseLiteralConvertingToNullPointer` tests `false` converting to object pointers and member pointers in calls and comparisons.

## Dependencies
The file depends on `%check_clang_tidy`, C++98 mode, and `<cstddef>` for `NULL`.

## Integration Points
It integrates the checker's replacement spelling with the active language standard. It complements the default C++ test, which can use `nullptr`.

## Risks
Using modern fix-it spellings in C++98 would break compilation. Member pointer null checks are also distinct from ordinary pointer checks and must be handled explicitly.

## Test/Build Signals
Expected diagnostics and fixes show replacements such as `pointer != 0`, `memberPointer == 0`, and `functionTaking<int*>(0)`.
