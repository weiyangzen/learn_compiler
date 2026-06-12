# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-format-fmt.cpp

## Purpose
This focused test verifies migration from `fmt::sprintf` to `fmt::format` using `modernize-use-std-format` configuration.

## Important APIs/Data Structures
The file declares a templated `fmt::sprintf` returning `std::basic_string` and a simple caller `fmt_sprintf_simple`.

## Control Flow
The check runs with strict mode, `StrFormatLikeFunctions: 'fmt::sprintf'`, replacement `fmt::format`, and header `<fmt/core.h>`. The single call should be rewritten.

## Dependencies
It depends on `<string>`, templated function matching, format-string conversion, and custom header insertion.

## Integration Points
The file validates that the check can target third-party namespace functions rather than only Abseil or standard names.

## Risks
The check could fail to match templated format functions or confuse the source function namespace with the replacement namespace.

## Test/Build Signals
Passing requires insertion of `<fmt/core.h>` and replacement of `%s %d` with `{}` fields in `fmt::format`.
