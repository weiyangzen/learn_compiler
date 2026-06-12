# Research: sources/llvm-project/clang-tools-extra/clang-tidy/custom/QueryCheck.cpp

## Purpose
Provides implementation for `QueryCheck` in the query-based custom clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `QueryCheck`, `QueryCheck::QueryCheck`, `QueryCheck::registerMatchers`, `QueryCheck::check`.

## Control Flow
Configuration text is parsed into clang-query commands, supported `match` commands become dynamic matchers, and matched bound nodes drive warning/note emission. Lifecycle callbacks present: `registerMatchers`, `check`.

## Dependencies
includes `"QueryCheck.h"`, `"../../clang-query/Query.h"`, `"../../clang-query/QueryParser.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/ASTMatchers/Dynamic/VariantValue.h"`, `"clang/Basic/DiagnosticIDs.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/ADT/StringRef.h"`, `<string>`; namespace context `clang::tidy::custom`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `QueryCheck.h` and registered through the owning `custom` clang-tidy module.

## Risks
source comments identify known incomplete behavior.

## Test/Build Signals
successful compilation in the `custom` clang-tidy module.
