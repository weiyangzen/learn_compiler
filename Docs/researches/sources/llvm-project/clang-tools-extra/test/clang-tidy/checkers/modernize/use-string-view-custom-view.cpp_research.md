# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-string-view-custom-view.cpp

## Purpose
This test verifies that `modernize-use-string-view` honors custom replacement class configuration for selected string families.

## Important APIs/Data Structures
The source includes `<string>` and defines two returning functions: `Literal`, returning `std::string`, and `WLiteral`, returning `std::wstring`. The key data is the `ReplacementStringViewClass` option mapping `string=StringRef` and `u8string=U8StringRef`.

## Control Flow
Both functions simply return string literals. The check should diagnose both as avoidable string copies, but it should rewrite only the narrow `std::string` return type to the configured `StringRef`; `std::wstring` should still become `std::wstring_view`.

## Dependencies
It runs `%check_clang_tidy` in C++17-or-later mode with a check-specific YAML config. No external project headers are used beyond the test framework's standard include handling.

## Integration Points
The file links option parsing to return-type replacement logic and verifies that configured aliases are applied per string kind without suppressing default behavior for unconfigured kinds.

## Risks
Potential breakage includes ignoring the custom mapping, applying it to the wrong string type, or requiring a namespace qualification that the configured replacement intentionally does not include.

## Test/Build Signals
The `CHECK-MESSAGES` lines require diagnostics naming `StringRef` and `std::wstring_view`; `CHECK-FIXES` requires exact replacement of function return types.
