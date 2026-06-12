# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/isolate-declaration.cpp

## Purpose
Primary broad test for `readability-isolate-declaration`. It covers grouped declarations across primitive types, pointers, references, arrays, initialization styles, namespaces, control statements, exception-related code, macros, and cases that intentionally should not be fixed.

## Important APIs/Data Structures
Uses `<cstddef>`, macro-defined types and variable names, `size_t`, pointer/reference declarators, arrays, templates, and local declarations. Test APIs include many `CHECK-MESSAGES` and `CHECK-FIXES` assertions.

## Control Flow
The file walks through positive examples that should warn and split, then negative or partial-fix examples where declarations are unsafe to separate. The RUN line enables exceptions so try/catch-related fixtures parse correctly.

## Dependencies
Depends on clang-tidy's `%check_clang_tidy`, FileCheck, C++ parsing, `<cstddef>`, and `-fexceptions` from the RUN line.

## Integration Points
This is the central regression fixture for the check and ties diagnostics, source range selection, macro handling, and fix-it generation into one lit test.

## Risks
The check rewrites declarations whose spelling may differ from semantic type structure. Macros, arrays, and pointer/reference binding are high-risk because a fix can alter types or fail to compile.

## Test/Build Signals
A passing run emits 46 expected warnings and matches 121 fix lines, making it a high-signal test for broad rewrite stability.
