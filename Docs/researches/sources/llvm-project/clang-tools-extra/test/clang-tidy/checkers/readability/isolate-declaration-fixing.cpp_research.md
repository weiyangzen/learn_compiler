# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/isolate-declaration-fixing.cpp

## Purpose
Focuses on fix-it behavior for `readability-isolate-declaration`, using compact examples where multiple declarations should be split cleanly.

## Important APIs/Data Structures
The fixture is mostly primitive declarations and declarator forms: pointers, references, arrays, initialized variables, and comma-separated names. FileCheck fix directives are the main assertion API.

## Control Flow
Each grouped declaration is followed by expected diagnostics and replacement output. The check must preserve type spelling, qualifiers, pointer stars, references, initializers, and semicolon placement after splitting.

## Dependencies
Runs with the default clang-tidy test configuration and has no includes. It depends on clang parser support for C++ declarator grammar.

## Integration Points
Serves as a focused companion to the larger isolate-declaration coverage by stressing source rewrite output rather than broad negative cases.

## Risks
Declarator splitting is easy to get wrong because C/C++ bind `*`, `&`, arrays, and initializers to individual declarators. Bad fixes can silently change types.

## Test/Build Signals
The lit run expects 9 diagnostics and 18 `CHECK-FIXES` lines from `%check_clang_tidy %s readability-isolate-declaration`.
