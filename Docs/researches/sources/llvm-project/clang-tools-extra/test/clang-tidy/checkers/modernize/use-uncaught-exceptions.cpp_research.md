# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-uncaught-exceptions.cpp

## Purpose
This file tests `modernize-use-uncaught-exceptions`, which replaces deprecated `std::uncaught_exception` use with `std::uncaught_exceptions` in C++17-or-later.

## Important APIs/Data Structures
The file declares a global `uncaught_exception`, namespace `std` functions `uncaught_exception` and `uncaught_exceptions`, a macro `MACRO` expanding to `std::uncaught_exception`, and templates `doSomething` and `doSomething2`.

## Control Flow
`no_warn` exercises unqualified global calls that should remain untouched. `warn` covers direct qualified calls, using declarations, unqualified calls after `using std::uncaught_exception`, boolean initialization, macro expansion, function-pointer arguments, taking addresses, and template non-type arguments.

## Dependencies
The RUN line uses `%check_clang_tidy` in C++17-or-later mode. No standard header is included; the relevant `std` functions are mocked locally.

## Integration Points
The test integrates with name lookup, using declaration replacement, macro expansion diagnostics, and fix-it policy for expressions where replacing the function object could change type. Boolean contexts require converting `uncaught_exceptions()` to a comparison against zero.

## Risks
The main risk is confusing a user-defined global `uncaught_exception` with the deprecated standard function. Another risk is producing unsafe fix-its for function pointer or template argument contexts where the new API has a different type.

## Test/Build Signals
Expected diagnostics appear only for references resolving to `std::uncaught_exception`. Fix-its replace direct calls, using declarations, and boolean initialization when safe, while macro and function-pointer cases warn without changing the sensitive spelling.
