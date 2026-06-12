# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/raw-string-literal.cpp

## Purpose
This is the broad regression suite for `modernize-raw-string-literal`. It validates conversion of escaped string literals to raw string literals across ordinary initializers, function arguments, templates, macro-adjacent code, and user-defined literals.

## Important APIs/Data Structures
The test data consists of `char const *const` string initializers, preprocessor macros such as `TRICK`, `HAT`, and `SUBST`, function templates `fn<T>`, explicit specializations, and a user-defined literal namespace. Important checker concepts are escape decoding, delimiter selection, replacement length policy, and preservation of suffixes such as `_abc`.

## Control Flow
The checker is run with `ReplaceShorterLiterals: true`, so many strings with backslashes, quotes, question marks, regex-like content, paths, sentinel-like text, octal escapes, and hex escapes are candidates. Negative examples cover escapes whose semantics should not be altered, macro stringification, and cases where a raw literal would not be correct.

## Dependencies
The file is standalone C++ test input and depends on clang-tidy's test harness. It defines the minimal user-defined literal machinery locally rather than including standard library headers.

## Integration Points
It exercises raw-string fix-it generation from declarations, template bodies, explicit specializations, function calls, and UDL expressions. It also probes macro boundaries where the checker must distinguish written literals from macro-generated or stringified text.

## Risks
The checker can corrupt semantics if it rewrites multibyte escapes, macro-generated text, or literals with suffixes incorrectly. Delimiter collision handling and line-preserving fixes are also risks because raw string delimiters must be unique within each payload.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy` with `modernize-raw-string-literal` and `ReplaceShorterLiterals: true`. The primary signals are matched warnings and fixed forms such as `R"(...)"`, numbered delimiter variants, and preserved user-defined literal suffixes.
