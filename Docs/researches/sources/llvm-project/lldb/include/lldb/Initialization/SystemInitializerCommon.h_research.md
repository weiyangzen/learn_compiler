# Research: sources/llvm-project/lldb/include/lldb/Initialization/SystemInitializerCommon.h

## Purpose
Declares the common concrete initializer shared by LLDB tools and embeddings.

## Important APIs and Data Structures
`SystemInitializerCommon` derives from `SystemInitializer` and centralizes initialization of subsystems common to debugger instances, typically host, logging, plugin, and utility layers.

## Control Flow
Lifetime management calls the common initializer once, concrete tool initializers can extend it, and termination tears down common state.

## Dependencies
Depends on `SystemInitializer` and the common LLDB subsystems registered by its implementation.

## Integration Points
Used by LLDB drivers and libraries as the baseline initializer before tool-specific features are added.

## Risks
Adding dependencies here changes global startup cost and ordering for all LLDB embeddings. Reentrancy and double-termination must remain guarded by the lifetime manager.

## Test/Build Signals
Signals include LLDB startup tests, API initialization tests, and builds of all tools that link the common initializer.
