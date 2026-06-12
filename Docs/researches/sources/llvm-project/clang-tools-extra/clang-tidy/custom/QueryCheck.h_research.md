# Research: sources/llvm-project/clang-tools-extra/clang-tidy/custom/QueryCheck.h

## Purpose
Provides implementation for `QueryCheck` in the query-based custom clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `QueryCheck`.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; the implementation emits diagnostics from matched source constructs.

## Dependencies
includes `"../ClangTidyCheck.h"`, `"clang/ASTMatchers/Dynamic/VariantValue.h"`, `"clang/Basic/DiagnosticIDs.h"`, `"llvm/ADT/DenseMap.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/ADT/StringMap.h"`; namespace context `clang::tidy::custom`; Clang AST matcher engine.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `custom` clang-tidy module.
