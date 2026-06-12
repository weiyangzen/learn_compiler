# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ExceptionAnalyzer.cpp

## Purpose
Implements an interprocedural-ish exception behavior analyzer for clang-tidy checks, identifying whether functions or statements can throw and which exception types may escape.

## Important APIs/Data Structures
Implements `ExceptionAnalyzer::ExceptionInfo` operations, public `analyze` overloads, and recursive `throwsException` helpers. Important data structures are `ExceptionInfo::Throwables`, `ThrowInfo`, `CallStack`, the `FunctionCache`, ignored exception name set, and configuration booleans for missing/unannotated functions.

## Control Flow
Function analysis first checks recursion/cache and exception specifications, then analyzes visible bodies and constructor initializers. Statement analysis handles throw expressions, rethrows, try/catch filtering, default initializers, coroutine bodies, lambda capture initializers, child statements, direct calls, and constructor calls. Catch filtering removes caught exception types using C++ handler matching rules for same types, public bases, pointer conversions, function pointer conversions, qualification conversions, and `nullptr_t`. After analysis, ignored exception names and `std::bad_alloc` can be filtered.

## Dependencies
Depends on `ExceptionAnalyzer.h` and Clang AST type/function/statement APIs. It encodes pieces of C++ exception matching and pointer qualification conversion rules locally.

## Integration Points
Used by checks that need semantic evidence of whether code can throw, such as exception-escape or noexcept-related diagnostics. It also consults exception specs through `FunctionProtoType::canThrow`.

## Risks
The analyzer is necessarily approximate. Missing definitions, dependent noexcept expressions, unresolved specs, calls through indirect callees, and unknown constructs can produce `Unknown` or configurable synthetic throwing behavior. Pointer and catch matching rules are complex and language-version sensitive. Cache results are stored before ignored-exception filtering to preserve reusable raw information.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Strong tests should cover throw/rethrow, try/catch hierarchies, pointer exception handlers, coroutines, lambdas, constructors, missing definitions, noexcept specs, ignored exceptions, and recursion.
