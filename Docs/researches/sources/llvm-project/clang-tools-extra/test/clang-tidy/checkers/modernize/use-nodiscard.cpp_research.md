# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nodiscard.cpp

## Purpose
This is the broad regression test for `modernize-use-nodiscard`, using a custom `NO_DISCARD` replacement in C++17-or-later mode.

## Important APIs/Data Structures
The file declares `Foo`, templates such as `Bar`, aliases, typedefs, lambdas, nodiscard return types, `std::function`/`boost::function` stubs, and macros for existing attributes. It tests positive const query-style methods and many negative cases.

## Control Flow
The check runs with `ReplacementString: 'NO_DISCARD'`. It should add the macro to suitable declarations only, avoid definitions and lambdas, and skip functions whose return types are already nodiscard or whose parameters imply mutation or unsafe inference.

## Dependencies
It depends on `<string>`, local stubs for `std::function` and `boost::function`, Clang attribute recognition, template analysis, and macro visibility.

## Integration Points
The test integrates check configuration, function-declaration matching, attribute detection, return-type inspection, template handling, and source insertion before qualifiers such as `virtual`, `inline`, and `const`.

## Risks
High-risk areas are false positives on mutable APIs, variadics, parameter packs, conversion functions, definitions, and functions returning already-nodiscard class types. Incorrect insertion order around specifiers is also guarded.

## Test/Build Signals
Passing requires all expected `NO_DISCARD` diagnostics and fixes while preserving the many documented negative cases.
