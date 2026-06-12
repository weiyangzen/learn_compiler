# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantStringCStrCheck.cpp

## Purpose
Implements detection of unnecessary `std::basic_string::c_str()` or `data()` calls when string/string_view APIs can accept the string object directly.

## Important APIs/Data Structures
Defines matcher `isBoundToLValue` for `MaterializeTemporaryExpr`. The constructor populates `StringParameterFunctions`, adding `::std::format` in C++20 and `::std::print` in C++23. The core bound nodes are `call`, `arg`, and `member`.

## Control Flow
`registerMatchers` builds string object/pointer matchers and finds c_str/data calls in string and string_view constructors, string comparisons and assignments, append/assign/compare/find/insert methods, LLVM `StringRef`/`Twine` constructors, and configured string-parameter functions. `check` replaces the c_str/data call with the source string expression, formatting pointer calls as dereferences when the member access used `->`.

## Dependencies
Uses local fix-it, matcher, and option utilities, clang lexer/tooling fix-it helpers, AST matchers, and string-like constructor/method AST nodes.

## Integration Points
Registered as `readability-redundant-string-cstr`; declared by `RedundantStringCStrCheck.h`.

## Risks
Temporary lifetime is guarded for constructor cases by excluding rvalue temporary parents not bound to lvalues. Pointer member calls require dereference formatting. The configurable function list uses regex-name matching and may broaden diagnostics.

## Test/Build Signals
Tests should include string constructors, string_view constructors, operator comparisons, assignment, append/find/insert/compare overloads, `StringRef`/`Twine`, C++20/23 format/print additions, pointer calls, and temporary lifetime exclusions.
