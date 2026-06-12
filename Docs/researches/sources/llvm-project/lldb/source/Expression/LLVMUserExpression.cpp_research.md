# Research: sources/llvm-project/lldb/source/Expression/LLVMUserExpression.cpp

## Purpose

`LLVMUserExpression.cpp` implements the LLVM-backed execution half of LLDB user expressions. It prepares materialized expression state, chooses between IR interpretation and JIT execution, runs the expression, dematerializes side effects, and returns the persistent result variable.

## Important APIs and Data Structures

- `LLVMUserExpression::DoExecute()` is the main execution entry point for parsed LLVM expressions.
- `PrepareToExecuteJITExpression()` allocates the materialized argument/result struct and, for interpreted expressions, a host-only stack frame.
- `FinalizeJITExecution()` dematerializes expression state and extracts the result variable.
- Members used here include `m_execution_unit_sp`, `m_materializer_up`, `m_dematerializer_sp`, `m_jit_start_addr`, `m_can_interpret`, `m_materialized_address`, `m_stack_frame_bottom`, `m_stack_frame_top`, and `m_jit_module_wp`.

## Control Flow

`DoExecute()` rejects expressions with neither JIT code nor interpreter support, prepares the materialized struct, and branches on `m_can_interpret`. The interpreter path obtains the LLVM module/function from the execution unit, builds argument addresses with `AddArguments()`, and invokes `IRInterpreter::Interpret()` using the preallocated host stack range. The JIT path requires a thread, builds a `ThreadPlanCallUserExpression` for `m_jit_start_addr`, runs it through `Process::RunThreadPlan()`, and reports special outcomes such as interruption, breakpoints, debug stops, vanished threads, or generic execution failure.

After either execution path, `FinalizeJITExecution()` calls the dematerializer with the expression stack bounds, reports dematerialization failures, obtains the result with `GetResultAfterDematerialization()`, transfers its address if present, and clears the dematerializer.

## Dependencies

The file depends on `UserExpression`, `IRExecutionUnit`, `IRInterpreter`, `Materializer`, `IRMemoryMap`, `ThreadPlanCallUserExpression`, target/process/thread execution context APIs, `ABI` stack-frame sizing, `HostInfo::GetPageSize()`, diagnostics, logging, symbols/modules, and value-object result handling.

## Integration Points

This class is normally created by language-specific expression plugins during `UserExpression::Evaluate()`. It bridges parse products to runtime execution: materializer entities provide the argument struct, `IRExecutionUnit` owns generated code and memory, `IRInterpreter` handles no-JIT execution, and thread plans handle inferior calls. The destructor removes any JIT module from the target image list.

## Risks

Execution correctness depends on the original execution context still matching the frame and process captured at parse time. The interpreted path uses host-only memory and a synthetic stack; the JIT path mutates the inferior and must recover cleanly after interrupts or breakpoints. Reusing `m_materialized_address` and `m_stack_frame_bottom` across executions requires that allocations remain valid. Dematerialization failures can leave side effects unapplied or results unavailable.

## Test/Build Signals

Build signals include successful linkage with expression, target, symbol, and thread-plan components. Runtime signals include tests for interpreted expressions, JIT expressions, expressions interrupted by control-C, expressions hitting breakpoints, thread-vanished diagnostics, materialized struct allocation errors, persistent result transfer, and cleanup of JIT modules from target images.
