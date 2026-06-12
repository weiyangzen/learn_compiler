# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdFormatCheck.cpp

## Purpose
Implements conversion of `absl::StrFormat` or configured str-format-like functions to `std::format` or another configured replacement function.

## Important APIs/Data Structures
Important APIs are `utils::FormatStringConverter`, `utils::IncludeInserter`, regex-based function-name matching, and options `StrictMode`, `StrFormatLikeFunctions`, `ReplacementFormatFunction`, and `FormatHeader`.

## Control Flow
Construction normalizes defaults, `registerPPCallbacks` stores the preprocessor, `registerMatchers` finds calls with ordinary string literal format arguments, and `check` delegates format conversion/fix generation to `FormatStringConverter`.

## Dependencies
Depends on clang AST matchers, lexer/source-manager services, local options utilities, and the shared format-string converter.

## Integration Points
Integrated as a modernize check with optional include insertion for `<format>` when replacing with `std::format`.

## Risks
Risks are mostly converter coverage: unsupported format features, non-ordinary string literals, macro-expanded calls, or custom replacement functions may produce diagnostics without fixes.

## Test/Build Signals
Build signal is availability of `FormatStringConverter` and preprocessor callbacks. Tests should cover default Abseil matching, custom regex lists, strict mode, header override, and conversion rejection reasons.
