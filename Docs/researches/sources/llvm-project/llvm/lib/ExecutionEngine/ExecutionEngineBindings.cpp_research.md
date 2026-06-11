# Research: sources/llvm-project/llvm/lib/ExecutionEngine/ExecutionEngineBindings.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/ExecutionEngineBindings.cpp`
- Purpose: C API bindings over `ExecutionEngine`, `GenericValue`, MCJIT configuration, and JIT event listener setup.
- Important symbols: `LLVMCreateExecutionEngineForModule`, `LLVMCreateInterpreterForModule`, `LLVMCreateJITCompilerForModule`, `LLVMCreateMCJITCompilerForModule`, `LLVMRunFunction`, `LLVMRunFunctionAsMain`, `LLVMGetFunctionAddress`, `LLVMCreateSimpleMCJITMemoryManager`.
- Dependencies/configuration: wraps C++ APIs from `ExecutionEngine`, `RTDyldMemoryManager`, `TargetOptions`, and `CodeGenCWrappers`; uses `DEFINE_SIMPLE_CONVERSION_FUNCTIONS` for opaque C handles.
- Integration role: stable FFI layer for tools using `llvm-c/ExecutionEngine.h`; also conditionally provides null constructors for unavailable JIT event listeners based on compile-time macros.
- Risks: ownership transfer is sharp-edged (`LLVMModuleRef` is wrapped into `unique_ptr<Module>` and consumed); `LLVMRemoveModule` ignores the boolean return from `removeModule`; some APIs are stubs (`LLVMFreeMachineCodeForFunction`, `LLVMRecompileAndRelinkFunction`).
- Study notes: MCJIT options handling is defensive against struct-size mismatches across LLVM versions, which is an ABI compatibility pattern worth remembering.
