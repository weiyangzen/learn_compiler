# Research: sources/llvm-project/clang-tools-extra/clang-tidy/custom/CustomTidyModule.cpp

## Purpose
Registers the query-based custom clang-tidy module and maps public check names to implementation classes.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `CustomModule`, `CustomChecksRegisterInitializer`.

## Control Flow
Module construction is static: clang-tidy loads the registry entry, calls `addCheckFactories`, and registers these check names: `custom-module`.

## Dependencies
includes `"../ClangTidy.h"`, `"../ClangTidyModule.h"`, `"../ClangTidyOptions.h"`, `"QueryCheck.h"`, `"llvm/ADT/SmallSet.h"`, `"llvm/ADT/SmallString.h"`, `"llvm/ADT/StringRef.h"`, `<cassert>`, `<memory>`; namespace context `clang::tidy`, `custom`.

## Integration Points
Exposes clang-tidy check/module names `custom-module` to the registry.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `custom` clang-tidy module.
