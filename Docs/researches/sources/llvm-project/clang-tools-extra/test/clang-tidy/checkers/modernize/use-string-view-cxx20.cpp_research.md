# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-string-view-cxx20.cpp

## Purpose
This C++20-specific test verifies `modernize-use-string-view` support for all standard string-view character families, including `char8_t`.

## Important APIs/Data Structures
The test includes `<string>` and uses `std::string`, `std::wstring`, `std::u8string`, `std::u16string`, and `std::u32string`. Expected replacements are the corresponding `std::*string_view` types.

## Control Flow
Each function returns a static literal of the matching encoding. The check should recognize the return as safe to view and rewrite the function return type while leaving the returned literal intact.

## Dependencies
The RUN line requires C++20-or-later because `std::u8string` and `std::u8string_view` depend on `char8_t` support.

## Integration Points
The file connects language-standard selection to the checker's mapping from `std::basic_string<CharT>` specializations to the matching view aliases.

## Risks
The main risk is incomplete character-kind handling, especially confusing UTF-8 `u8` literals with ordinary `char` string literals or missing `u16`/`u32` mappings.

## Test/Build Signals
Diagnostics and fix-its are checked for each function. A failure usually means the checker no longer recognizes a safe literal return or emits the wrong view type.
