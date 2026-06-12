# Research: sources/llvm-project/flang/include/flang/FrontendTool/Utils.h

## Purpose
This header declares the top-level utility that executes the action described by a configured Flang `CompilerInstance`.

## Important APIs/Data Structures
The sole API is `executeCompilerInvocation(CompilerInstance *flang)`, returning `true` on success. The header forward-declares `CompilerInstance`.

## Control Flow
Frontend tooling configures a `CompilerInstance` and passes it to `executeCompilerInvocation()`. The implementation is responsible for choosing and executing the requested frontend action based on the compiler invocation.

## Dependencies
This header has minimal dependencies and only requires the `Fortran::frontend` namespace and forward declaration. That keeps frontend tool users insulated from full action and instance internals.

## Integration Points
Command-line driver and frontend tool entry points call this function after argument parsing and instance setup. It bridges invocation options to concrete `FrontendAction` execution.

## Risks
The pointer parameter can be null; callers and implementation must handle or reject that. Because action selection is hidden in implementation, tests must cover all supported `ActionKind` mappings.

## Test/Build Signals
Tool-level tests should verify that configured invocations execute the correct action and return false on setup/action failure. Build signals are mainly linkage to the implementation file.
