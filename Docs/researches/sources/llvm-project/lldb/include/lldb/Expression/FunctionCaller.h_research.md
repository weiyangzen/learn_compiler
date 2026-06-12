# Research: sources/llvm-project/lldb/include/lldb/Expression/FunctionCaller.h

## Purpose
Defines `FunctionCaller`, an `Expression` subclass that wraps a target function call by synthesizing a JIT-compiled wrapper taking a single argument-structure pointer. It lets LLDB reuse one compiled calling stub for functions with the same signature and delegates calling-convention details to the expression parser/compiler.

## Important APIs/Data Structures
`FunctionCaller`, `CompileFunction`, `InsertFunction`, `WriteFunctionWrapper`, `WriteFunctionArguments`, `ExecuteFunction`, `GetThreadPlanToCallFunction`, `FetchFunctionResults`, and `DeallocateFunctionResults`. State includes `IRExecutionUnit`, `ExpressionParser`, wrapper function/struct names and text, argument `ValueList`, member offsets, return offset/size, and JIT/compile flags.

## Control Flow
A client constructs the caller with an execution scope, return type, target function address, default arguments, and name. `CompileFunction` is implemented by a language-specific subclass; `InsertFunction` ensures the wrapper is compiled/JITed and writes the argument struct; execution either runs through `ExecuteFunction` or produces a `ThreadPlan` for the caller to schedule. Results are read back from the materialized struct and argument storage can be explicitly freed.

## Dependencies
Depends on `Address`, `Value`, `Expression`, `ExpressionParser`, and `CompilerType`, plus standard containers. The header references LLDB execution, thread, module, diagnostic, and expression option types through private/forward declarations.

## Integration Points
Sits between expression parsing/JIT infrastructure and target thread execution. It owns the generated wrapper text consumed by parser implementations and holds the `IRExecutionUnit` whose code becomes executable in the process.

## Risks
Lifetime ordering matters because the parser must be destroyed before the execution unit. Incorrect struct size/member offsets, stale argument addresses, or mixing compiled/JIT flags can corrupt target memory or call the wrong function. Callers must also honor ownership rules for externally supplied argument-structure addresses.

## Test/Build Signals
Build coverage comes from compiling expression-call code that includes this header. Test signals should exercise direct `ExecuteFunction`, manual `InsertFunction` plus repeated argument writes, thread-plan execution, result fetching, and invalid address/error paths.
