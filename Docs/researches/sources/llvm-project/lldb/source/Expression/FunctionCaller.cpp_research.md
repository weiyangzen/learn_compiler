# Research: sources/llvm-project/lldb/source/Expression/FunctionCaller.cpp

## Purpose
`FunctionCaller.cpp` implements LLDB's helper for calling a target function through a generated wrapper expression. It compiles/JITs the wrapper, writes argument structs into target memory, creates a call-function thread plan, executes it, and reads back the result.

## Important APIs/Data Structures
- `FunctionCaller` derives from `Expression` and stores parser/execution-unit state, wrapper names, function address, return type, argument values, struct layout offsets, wrapper-argument allocations, and compile/JIT flags.
- `WriteFunctionWrapper` prepares and JITs the wrapper with `ExpressionParser::PrepareForExecution`.
- `WriteFunctionArguments` allocates/fills the target-side argument struct.
- `InsertFunction` compiles, writes the wrapper, and writes arguments.
- `GetThreadPlanToCallFunction` creates a `ThreadPlanCallFunction`.
- `ExecuteFunction` orchestrates compile, insert, run, fetch, and cleanup.

## Control Flow
Construction captures the process and target context. `WriteFunctionWrapper` validates process identity, stopped state, and compiled state, then JITs the wrapper and optionally appends a JIT module with debug info to the target images. `WriteFunctionArguments` allocates or reuses an argument block, writes the callable function address into the first field, validates argument count, and writes scalar argument values at parsed member offsets. `ExecuteFunction` adjusts expression options for utility function calls, ensures the wrapper and args exist, runs a controlling thread plan, reads the return value from the argument struct, and deallocates temporary arguments when it owns them.

## Dependencies
The file depends on `FunctionCaller.h`, `DiagnosticManager`, `IRExecutionUnit`, `ThreadPlanCallFunction`, `ExecutionContext`, `Process`, `Target`, `Thread`, `Value`, `ValueList`, `Module`, `Progress`, logging, and state/error utilities.

## Integration Points
Expression commands, language runtimes, and utility calls use `FunctionCaller` to invoke target functions. It integrates with concrete parser subclasses through `CompileFunction`, with `IRExecutionUnit` for JIT placement, with target images for debug JIT modules, and with process/thread execution for actual calls.

## Risks
The process must be stopped and match the stored process; stale execution contexts fail. Argument struct layout must match compiler-generated wrapper expectations. Only scalar argument writing is implemented here, with special pointer host-address handling. Target function calls can execute user code, hit breakpoints if debug utility mode changes options, or leave allocations if cleanup paths are bypassed. Return fetching assumes the return value lives at `m_return_offset` and has scalar-readable size.

## Test/Build Signals
Tests should cover simple function calls, wrong argument counts, reused argument blocks, process mismatch, running-process rejection, debug-info JIT module insertion/removal, scalar return fetching, void/no-return edge cases, and cleanup. Build signals track parser APIs, `ThreadPlanCallFunction`, `Process::AllocateMemory/WriteScalarToMemory`, and `Value` layout APIs.
