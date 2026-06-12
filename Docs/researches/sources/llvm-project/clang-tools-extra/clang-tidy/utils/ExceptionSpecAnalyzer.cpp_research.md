# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ExceptionSpecAnalyzer.cpp

## Purpose
Implements analysis of declared exception specifications, especially for defaulted special members and defaulted comparison operators, without analyzing function bodies for actual throw expressions.

## Important APIs/Data Structures
Implements `ExceptionSpecAnalyzer::analyze`, `analyzeImpl`, `analyzeUnresolvedOrDefaulted`, `analyzeRecord`, `analyzeFieldDecl`, `analyzeBase`, `analyzeFunctionEST`, `hasTrivialMemberKind`, and `getDefaultableMemberKind`. Uses a `DenseMap<const FunctionDecl *, State>` cache and `DefaultableMemberKind` classification.

## Control Flow
`analyze()` inserts a temporary not-throwing cache entry to break recursion, computes the actual state, and updates the cache. `analyzeImpl()` handles missing prototypes, unresolved/defaulted specs, and normal function exception-spec analysis. Defaulted member analysis walks base classes, virtual bases, and fields for the relevant member kind, using triviality as an immediate not-throwing signal and existing defaulted methods when available. `analyzeFunctionEST()` interprets `canThrow()` and evaluates non-dependent `noexcept` boolean expressions when needed.

## Dependencies
Depends on `ExceptionSpecAnalyzer.h`, Clang AST expression/type APIs, C++ record/method metadata, language options, and exception specification enums.

## Integration Points
Used by checks that need declared `noexcept`/throwing state rather than body-level exception discovery. Complements `ExceptionAnalyzer`, which performs deeper statement/call analysis.

## Risks
The analyzer returns `Unknown` for unresolved specs, missing prototypes, non-evaluable noexcept expressions, and nontrivial field/base cases without clear method specs. Recursive cache seeding avoids infinite recursion but can temporarily treat cycles as not-throwing during computation.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Tests should cover explicit noexcept, `noexcept(false)`, dependent noexcept, destructors, defaulted constructors/assignments/destructors, fields, bases, virtual bases, and C++20 comparison operators.
