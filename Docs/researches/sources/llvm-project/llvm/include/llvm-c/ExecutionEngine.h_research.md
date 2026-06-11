# Research: sources/llvm-project/llvm/include/llvm-c/ExecutionEngine.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/ExecutionEngine.h`
- Purpose: legacy C bindings for `ExecutionEngine`, interpreter, and MCJIT-style JIT execution.
- Important symbols/config: opaque refs for `LLVMExecutionEngineRef`, `LLVMGenericValueRef`, `LLVMMCJITMemoryManagerRef`; engine creation (`LLVMCreateExecutionEngineForModule`, `LLVMCreateJITCompilerForModule`, `LLVMCreateMCJITCompilerForModule`); `LLVMMCJITCompilerOptions`; runtime invocation (`LLVMRunFunction`, `LLVMRunFunctionAsMain`); address lookup and mapping APIs; custom MCJIT memory-manager callbacks.
- Dependencies/integration: depends on `Target.h`, `TargetMachine.h`, and `Types.h`; bridges modules and targets into executable machine code; `OrcEE.h` explicitly reuses some callback shapes for ORC compatibility.
- Risks/study notes: mixed ownership and error conventions matter: many APIs return `LLVMBool` plus `char **OutError` instead of `LLVMErrorRef`; modules and memory buffers are often transferred into the engine; MCJIT is older than ORC/LLJIT and likely a compatibility layer rather than the preferred forward path.
