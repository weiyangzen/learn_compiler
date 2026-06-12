# Research: sources/llvm-project/lldb/source/Expression/IRInterpreter.cpp

## Purpose

`IRInterpreter.cpp` implements LLDB's small LLVM IR interpreter for user expressions that can be evaluated without JIT-running target code. It validates that an expression module uses only supported IR patterns, then executes the function by maintaining a synthetic stack frame backed by `IRExecutionUnit` memory operations.

## Important APIs and Data Structures

- `IRInterpreter::CanInterpret()` checks module shape, instruction opcodes, comparison predicates, operand types, integer widths, and constant resolvability before interpretation is allowed.
- `IRInterpreter::Interpret()` executes a single LLVM function over supplied argument addresses, a stack range, an `IRExecutionUnit`, an `ExecutionContext`, and a timeout.
- `InterpreterStackFrame` maps LLVM `Value *` objects to process/host addresses, tracks current and previous basic blocks, owns synthetic stack allocation state, and converts values through `Scalar`, `DataExtractor`, and `DataLayout`.
- Helpers include `CanIgnoreCall()` for debug intrinsics, `CanResolveConstant()`, `ResolveConstantValue()`, `AssignValue()`, `EvaluateValue()`, and `MakeArgument()`.

## Control Flow

`CanInterpret()` first rejects modules with more than one function body, then walks every instruction in the requested function. It allows arithmetic, casts, loads/stores, branches, PHI nodes, GEPs, comparisons, selected floating conversions, optional calls, and debug intrinsics; it rejects vectors, primitive operands wider than 64 bits, unsupported constants, and unsupported comparison predicates.

`Interpret()` logs the module, builds an `InterpreterStackFrame` from the module `DataLayout` and caller-provided stack bounds, materializes function arguments as pointer slots, jumps to the entry block, and loops over instructions until return, timeout, interrupt, or error. Arithmetic and comparisons evaluate operands into `Scalar` values and write results back through the execution unit. Branches update the frame's current basic block and preserve `m_prev_bb` for PHI selection. Loads and stores dereference pointer slots and transfer typed byte buffers. Calls are handled only when supported: argument values are packed into `ABI::CallArgument` entries and run via `ThreadPlanCallFunctionUsingABI`.

## Dependencies

The file depends on LLVM IR classes, `DataLayout`, `APInt`, `APFloat`, LLDB `IRExecutionUnit`, `IRMemoryMap`-style memory operations exposed through the execution unit, `DiagnosticManager` status reporting, target/process/thread APIs, ABI call support, `Scalar`, `DataExtractor`, logging, and debugger interrupt checks.

## Integration Points

`LLVMUserExpression::DoExecute()` calls `IRInterpreter::Interpret()` when parsing marked an expression as interpretable. The interpreter shares memory semantics with JIT expression execution through `IRExecutionUnit`, so materialized arguments, persistent variables, and result storage use the same address model as the JIT path. Function-call interpretation integrates with normal LLDB thread plans and process expression-running state.

## Risks

The interpreter intentionally covers only a limited subset of LLVM IR; frontend or LLVM codegen changes can introduce new opcodes or constants that silently force fallback or produce setup errors. Address/value distinction is delicate because LLVM SSA values are represented as memory slots. Call handling has a fixed 16-argument buffer, supports only void/integer/pointer returns and integer/pointer arguments, and transfers host pointer data by querying allocation sizes. Timeout and interrupt checks happen per instruction, so expensive target calls still depend on thread-plan behavior.

## Test/Build Signals

Build signals include successful LLDB Expression compilation against the current LLVM IR API, especially opcode names, `DataLayout` allocation APIs, and `CallInst` accessors. Runtime signals include expression tests that exercise constant-only evaluation without JIT, arithmetic/cast/branch/PHI/load/store/GEP behavior, timeout and interrupt handling, unsupported IR fallback diagnostics, and interpreted expressions that call target functions through `ThreadPlanCallFunctionUsingABI`.
