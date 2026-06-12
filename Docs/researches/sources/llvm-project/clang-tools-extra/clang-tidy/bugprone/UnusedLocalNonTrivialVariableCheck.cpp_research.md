# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnusedLocalNonTrivialVariableCheck.cpp

## Purpose
Implements warnings for unused local variables of selected non-trivial C++ types such as mutexes, futures, strings, regexes, bitsets, and filesystem paths.

## Important APIs/data structures
Defines default include regexes, matchers for local/reference/referenced/unused/trivial state, options `IncludeTypes` and `ExcludeTypes`, and C++ traversal configuration.

## Control flow
If include patterns are nonempty, `registerMatchers()` selects unreferenced local definitions with local storage, non-reference and non-trivial type, no explicit unused marker, and matching included-but-not-excluded type names. `check()` reports variable name and type.

## Dependencies
Uses AST matchers, tidy matcher and option utilities, `LangOptions`, type triviality queries, and `TK_IgnoreUnlessSpelledInSource`.

## Integration points
Implements the paired header; module registration is outside the listed source files.

## Risks
Type selection is regex-based and may depend on desugared type names; placeholder variables are ignored only in C++26 mode.

## Test/build signals
Tests should cover defaults, include/exclude regexes, trivial types, references, exception variables, `[[maybe_unused]]`, C++26 placeholder vars, and traversal behavior.
