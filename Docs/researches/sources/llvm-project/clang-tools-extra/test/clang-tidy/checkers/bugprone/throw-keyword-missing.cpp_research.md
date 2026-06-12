# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/throw-keyword-missing.cpp

## Purpose
This fixture tests `bugprone-throw-keyword-missing`, warning when an exception-like temporary object is created as a standalone statement instead of being thrown.

## Important APIs/Data Structures
It declares mock `std::basic_string`, `std::exception`, `std::runtime_error`, regular classes, `RegularException`, templates, global/local exception objects, constructor-initializer cases, typedef-derived `RegularError`, `ExceptionRAII`, placement-new support, and lambda contexts.

## Control Flow
Functions compare suspicious standalone exception construction with valid throws, ordinary class construction, function arguments, variable initialization, return values, braced initialization, constructor initializer lists, catch bodies, placement new, and lambdas.

## Dependencies
The RUN line uses `%check_clang_tidy` with `-- -fexceptions`. FileCheck includes DAG diagnostics and a note pointing to the `std::exception` base declaration.

## Integration Points
The fixture validates exception-like type detection by inheritance and naming, statement-context analysis, suppression in initialization/argument/return contexts, typedef base handling, and lambda body diagnostics.

## Risks
The checker must avoid warning on RAII objects, placement new, and value construction used as an expression. Name-based exception detection can be noisy for classes containing "Exception".

## Test/Build Signals
Passing means suspicious standalone exception temporaries are diagnosed and valid construction contexts remain silent.
