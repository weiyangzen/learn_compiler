# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/IRDynamicChecks.h

## Purpose

`IRDynamicChecks.h` declares dynamic checker support for Clang expression IR. It defines the checker function container and the LLVM module pass that injects calls to those checkers.

## Important APIs and Data Structures

- `ClangDynamicCheckerFunctions` derives from `DynamicCheckerFunctions` with kind `DCF_Clang`.
- `Install(...)` installs process-specific checker utility functions.
- `DoCheckersExplainStop(...)` explains stops inside checker code.
- `m_objc_object_check` stores the Objective-C object checker utility.
- `IRDynamicChecks` derives from `llvm::ModulePass`.
- `runOnModule(...)`, `assignPassManager(...)`, and `getPotentialPassManagerType()` implement pass behavior.

## Control flow

Expression execution infrastructure installs checker functions for a process, then creates `IRDynamicChecks` for the expression wrapper function. The pass scans the module and inserts checks where supported checker functions exist.

## Dependencies

The header depends on LLDB dynamic checker and type definitions, LLVM pass declarations, and forward declarations for LLVM modules/basic blocks and LLDB execution/stream types.

## Integration points

This pass is part of the Clang expression execution preparation pipeline and uses `UtilityFunction` instances created by language runtimes.

## Risks

The pass is module-level but targets a named function, defaulting to `$__lldb_expr`; callers must pass the correct wrapper name for non-default expressions. Checker availability is runtime/language dependent.

## Test/Build Signals

Signals include pass-manager compatibility, successful checker installation before IR instrumentation, and no-op behavior when no supported checker functions are installed.
