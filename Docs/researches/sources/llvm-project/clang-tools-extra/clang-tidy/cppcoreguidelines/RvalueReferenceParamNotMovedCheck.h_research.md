# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/RvalueReferenceParamNotMovedCheck.h

## Purpose
Provides implementation for `RvalueReferenceParamNotMovedCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `RvalueReferenceParamNotMovedCheck`; language gate: C++11.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; the implementation emits diagnostics from matched source constructs.

## Dependencies
includes `"../ClangTidyCheck.h"`; namespace context `clang::tidy::cppcoreguidelines`.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
template instantiation handling can suppress or duplicate diagnostics.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; language-mode gating checks.
