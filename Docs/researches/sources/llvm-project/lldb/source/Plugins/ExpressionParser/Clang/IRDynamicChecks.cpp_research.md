# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/IRDynamicChecks.cpp

## Purpose

`IRDynamicChecks.cpp` installs and applies dynamic safety checks to LLVM IR generated for Clang expressions, currently focused on Objective-C message sends.

## Important APIs and Data Structures

- `ClangDynamicCheckerFunctions::Install(...)` asks the Objective-C language runtime to create an object checker utility function.
- `DoCheckersExplainStop(...)` maps stops in checker code to a user-facing explanation.
- `Instrumenter` scans IR first, records target instructions, then instruments them later.
- `ObjcObjectChecker` detects `objc_msgSend` variants and inserts checker calls before them.
- `IRDynamicChecks::runOnModule(...)` finds the expression function and applies checkers.

## Control flow

Installation checks the current process, detects Objective-C language context from target or frame, and creates the runtime object checker if appropriate. The module pass finds the expression function, scans for calls whose callee names match Objective-C messaging functions, records argument-position variants, then inserts calls to the checker function with receiver and selector operands. Verbose logging dumps modified IR.

## Dependencies

This file depends on LLVM IR module/function/instruction APIs, LLDB utility functions, execution context, target/process/frame language state, Objective-C language runtime support, diagnostics, and logging.

## Integration points

The checker utility function is target-resident code created by the Objective-C runtime and used by the expression IR pass. `ClangExpressionParser`/execution preparation can run this pass before JIT execution to reduce crashes from invalid Objective-C objects or selectors.

## Risks

Instrumentation relies on callee names and Objective-C ABI argument conventions, including struct-return variants. Super sends are detected but not instrumented. If the checker utility function is absent, the pass does nothing. The stop explanation is intentionally generic.

## Test/Build Signals

Signals include Objective-C expressions with message sends gaining checker calls in verbose IR logs, invalid object/selector sends stopping in checker code with an explanatory message, and non-Objective-C expressions avoiding unnecessary checker installation.
