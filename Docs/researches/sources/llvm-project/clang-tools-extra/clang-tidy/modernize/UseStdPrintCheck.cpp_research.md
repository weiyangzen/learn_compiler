# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdPrintCheck.cpp

## Purpose
Implements conversion of unused-return `printf`/`fprintf`-like calls to `std::print` or `std::println`, with format-string conversion.

## Important APIs/Data Structures
Important APIs are `FormatStringConverter`, `IncludeInserter`, regex option lists for printf/fprintf families, replacement function names, and helper matcher `unusedReturnValue`.

## Control Flow
The check matches calls used as statements or loop/branch bodies, determines the format argument offset, allows trailing newline removal, chooses print vs println, and applies converter fix-its plus optional `<print>` insertion.

## Dependencies
Depends on clang AST matchers, lexer services, options utilities, and the shared format-string converter.

## Integration Points
Integrated as a modernize check with C++23 gating for default `std::print`/`std::println`; custom replacements can run in C++.

## Risks
Risks include altering semantics when return values are used, unsupported format conversions, newline-removal edge cases, and configured function regexes that match non-printf-compatible APIs.

## Test/Build Signals
Build signals include preprocessor callback availability and C++23 language checks. Tests should cover default and custom functions, fprintf stream argument offset, strict mode, newline-to-println conversion, and GNU statement-expression suppression.
