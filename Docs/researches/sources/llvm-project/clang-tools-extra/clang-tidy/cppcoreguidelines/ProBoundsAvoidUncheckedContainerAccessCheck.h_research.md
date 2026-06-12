# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProBoundsAvoidUncheckedContainerAccessCheck.h

## Purpose
Provides implementation for `ProBoundsAvoidUncheckedContainerAccessCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProBoundsAvoidUncheckedContainerAccessCheck`, `OptionEnumMapping`, `FixModes`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; the implementation emits diagnostics from matched source constructs.

## Dependencies
includes `"../ClangTidyCheck.h"`; namespace context `clang::tidy::cppcoreguidelines`, `clang::tidy`.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; language-mode gating checks.
