# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/IntegerTypesCheck.h

## Purpose
Provides implementation for `IntegerTypesCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `IdentifierTable`, `IntegerTypesCheck`; language gate: C++ excluding Objective-C.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; the implementation emits diagnostics from matched source constructs.

## Dependencies
includes `"../ClangTidyCheck.h"`, `<memory>`; namespace context `clang`, `tidy::google::runtime`.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; language-mode gating checks.
