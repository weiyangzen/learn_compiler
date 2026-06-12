# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/UseEnumClassCheck.h

## Purpose
Provides implementation for `UseEnumClassCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `UseEnumClassCheck`; language gate: C++11.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; the implementation emits diagnostics from matched source constructs.

## Dependencies
includes `"../ClangTidyCheck.h"`; namespace context `clang::tidy::cppcoreguidelines`.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
macro handling is a false-positive/false-negative boundary.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; language-mode gating checks.
