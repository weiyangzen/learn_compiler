# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/SpecialMemberFunctionsCheck.h

## Purpose
Provides implementation for `SpecialMemberFunctionsCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `SpecialMemberFunctionsCheck`, `SpecialMemberFunctionKind`, `SpecialMemberFunctionData`, `DenseMapInfo`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check`, `onEndOfTranslationUnit` during the check lifecycle; the implementation emits diagnostics from matched source constructs.

## Dependencies
includes `"../ClangTidyCheck.h"`, `"llvm/ADT/DenseMapInfo.h"`; namespace context `clang::tidy::cppcoreguidelines`, `llvm`.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
macro handling is a false-positive/false-negative boundary; source comments identify known incomplete behavior.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; language-mode gating checks.
