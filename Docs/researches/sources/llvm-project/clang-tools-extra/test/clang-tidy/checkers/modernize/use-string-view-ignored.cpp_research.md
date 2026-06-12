# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-string-view-ignored.cpp

## Purpose
This test validates custom ignored-function configuration for `modernize-use-string-view`.

## Important APIs/Data Structures
The file uses `<string>` and several simple `std::string` returning functions. The key configuration is `IgnoredFunctions: 'GoodButIgnored;GoodTooButAlsoIgnored'`.

## Control Flow
The functions `toString`, `ToString`, and `to_string` return literals and should be diagnosed because the custom ignored list replaces the default ignored names. `GoodButIgnored` and `GoodTooButAlsoIgnored` return similarly safe literals but should not warn.

## Dependencies
It uses `%check_clang_tidy` in C++17-or-later mode with check-specific configuration passed on the RUN line.

## Integration Points
The test verifies the boundary between checker defaults and user configuration. It ensures name filtering is applied before fix-it generation, while normal return analysis still works for non-ignored names.

## Risks
Regressions could reintroduce default ignores when a custom list is set, fail to split semicolon-delimited names, or accidentally match substrings instead of full function names.

## Test/Build Signals
`CHECK-MESSAGES` and `CHECK-FIXES` are present only for the three non-ignored functions. Warnings for the explicitly ignored functions would fail the test.
