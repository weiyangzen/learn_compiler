# Research: sources/llvm-project/clang-tools-extra/clang-tidy/darwin/DarwinTidyModule.cpp

## Purpose
Registers the Darwin-specific clang-tidy module and maps public check names to implementation classes.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `DarwinModule`.

## Control Flow
Module construction is static: clang-tidy loads the registry entry, calls `addCheckFactories`, and registers these check names: `darwin-avoid-spinlock`, `darwin-module`.

## Dependencies
includes `"../ClangTidy.h"`, `"../ClangTidyModule.h"`, `"AvoidSpinlockCheck.h"`, `"DispatchOnceNonstaticCheck.h"`; namespace context `clang::tidy`, `darwin`.

## Integration Points
Exposes clang-tidy check/module names `darwin-avoid-spinlock`, `darwin-module` to the registry.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `darwin` clang-tidy module.
