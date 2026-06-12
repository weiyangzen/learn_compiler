# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-c-style-cast.c

## Purpose
This test validates `modernize-avoid-c-style-cast` behavior for a file with a `.c` source path and for the same file included into a C++ translation unit. It specifically checks that C-mode handling avoids inappropriate diagnostics while C++ parsing still diagnoses C-style casts.

## Important APIs/Data Structures
- `%check_clang_tidy %s modernize-avoid-c-style-cast %t -- -- -x c` checks C-language handling.
- Direct `clang-tidy --checks=-*,modernize-avoid-c-style-cast` invocations verify explicit C++ parsing and included-file behavior.
- `TEST_INCLUDE` controls self-inclusion through `#include "avoid-c-style-cast.c"`.
- Test casts include redundant same-type cast, const-removing cast, and typedef cast.

## Control Flow
The RUN commands first exercise the file as C, then force C++ parsing, then copy it to a generated main-file name and include the original with `-DTEST_INCLUDE`. In the source body, only the C++ parse is expected to emit the redundant cast warning and fix-it for `(const char*)cpc`; the other casts are present to test non-fix and included-file contexts.

## Dependencies
The test uses clang-tidy directly in addition to `%check_clang_tidy` because the helper normally appends a `.cpp` extension to the temporary input. It depends on FileCheck prefixes and the local file being includable through `-I%S`.

## Integration Points
This file integrates the check with clang-tidy's language mode detection, generated temporary filenames, header filtering, and included source diagnostics. It guards against treating all `.c` fixtures as C++ just because the test harness creates `.cpp` temporaries.

## Risks
Regressions could produce false positives in real C files, miss diagnostics when a C file is intentionally compiled as C++, or produce fixes in an included context incorrectly. The self-include setup is also sensitive to diagnostic filtering and path handling.

## Test/Build Signals
The RUN block uses `%check_clang_tidy`, `clang-tidy`, `cp`, and `FileCheck` with `-implicit-check-not='{{warning|error}}:'`. Passing requires the expected redundant cast warning and fix in C++ contexts with no stray diagnostics.
