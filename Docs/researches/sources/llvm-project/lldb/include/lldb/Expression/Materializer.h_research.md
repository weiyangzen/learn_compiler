# Research: sources/llvm-project/lldb/include/lldb/Expression/Materializer.h

## Purpose
Declares the machinery that builds and later tears down the materialized argument/result struct used by expression execution.

## Important APIs/Data Structures
`Materializer`, nested `Dematerializer`, `PersistentVariableDelegate`, and abstract `Entity`. Public add methods cover persistent variables, stack variables, value objects, result variables, symbols, and registers. Entity hooks are `Materialize`, `Dematerialize`, `DumpToLog`, and `Wipe`.

## Control Flow
Clients add entities to the materializer, which computes struct offsets and alignment. `Materialize` writes entity contents into an `IRMemoryMap` allocation for a stack frame. The returned `Dematerializer` later copies side effects/results back, wipes temporary storage, and remembers frame identity through weak thread and stack IDs.

## Dependencies
Depends on `IRMemoryMap`, `TaggedASTType`, `StackFrame`, `Status`, and LLDB private type aliases for variables, value objects, symbols, registers, and expression variables.

## Integration Points
Used by `UserExpression` implementations to expose local variables, registers, persistent variables, and results to generated/interpreted expression code.

## Risks
Offsets and alignment must match the compiler-generated struct layout. Dematerialization after a frame changes can copy data into the wrong context. Delegates must survive long enough for `DidDematerialize` callbacks.

## Test/Build Signals
Tests should materialize locals/registers/results, dematerialize side effects, verify alignment/size, exercise `Wipe`, and cover invalid or stale frame scenarios.
