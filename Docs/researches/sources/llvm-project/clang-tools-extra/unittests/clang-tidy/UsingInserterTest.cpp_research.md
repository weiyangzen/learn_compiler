# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/UsingInserterTest.cpp

## Purpose
This file tests `utils::UsingInserter`, which helps checks add or reuse `using` declarations so fully qualified names can be shortened safely. The synthetic check rewrites function calls to `::foo::func` or `func` depending on scope conflicts.

## Important APIs/data structures
- `InsertUsingCheck` derives from `ClangTidyCheck`, matches `callExpr`, lazily owns a `std::unique_ptr<UsingInserter>`, and uses `createUsingDeclaration` plus `getShortName`.
- `runChecker` creates a virtual `foo.h` with `namespace foo` and `void func()`.
- Diagnostics include both optional using-declaration insertion and callee replacement fix-its.

## Control flow
- For each matched call, the checker creates/reuses the inserter, asks for a using declaration, and replaces the callee spelling.
- Tests verify reuse of an existing using declaration in an anonymous namespace, reuse of a global using declaration, and avoidance of shortening when a local variable named `func` conflicts.

## Dependencies
- Depends on `../clang-tidy/utils/UsingInserter.h`, clang AST matchers, clang-tidy test support, and GoogleTest.
- Uses virtual file contents rather than real headers.

## Integration points
- Models production check behavior where a helper emits both scope-level declarations and local expression rewrites.
- Tests name lookup and conflict detection before fix-its are applied.

## Risks
- The test-only checker is stateful and intended for one test/source manager at a time.
- Scope conflict analysis must prevent introducing ambiguous or shadowed `func` calls.
- Exact output strings make insertion placement and whitespace part of the test contract.

## Test/build signals
- Build signal: helper header and clang-tidy matcher infrastructure compile.
- Runtime signal: all three GoogleTest cases produce the exact expected rewritten code and warning counts.
