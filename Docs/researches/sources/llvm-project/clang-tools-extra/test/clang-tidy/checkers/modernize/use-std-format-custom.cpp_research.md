# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-format-custom.cpp

## Purpose
This test validates `modernize-use-std-format` with custom printf-like string-formatting functions and a custom replacement function.

## Important APIs/Data Structures
Fixtures include `strprintf`, `mynamespace::strprintf2`, `any_format_type_strprintf`, custom replacement `fmt::format`, and unsupported format-parameter types.

## Control Flow
The file runs in strict and non-strict modes with configured `StrFormatLikeFunctions`, `ReplacementFormatFunction`, and `FormatHeader`. It checks converted format strings, `c_str()` removal, and strict-mode casts.

## Dependencies
It depends on `<cstdio>`, `<string>`, format-string conversion logic, check option parsing, and header insertion for `<fmt/core.h>`.

## Integration Points
The test connects name matching for custom functions with the shared format converter and replacement-header machinery.

## Risks
Risks include matching unnamed declarations incorrectly, converting non-string format parameters, missing strict casts, or adding the wrong header.

## Test/Build Signals
Passing requires `fmt::format` fixes, `<fmt/core.h>` insertion, strict/non-strict suffix differences, and no fixes for wide or non-string format parameters.
