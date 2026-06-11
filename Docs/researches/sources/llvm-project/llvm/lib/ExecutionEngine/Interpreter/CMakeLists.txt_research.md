# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Interpreter/CMakeLists.txt

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Interpreter/CMakeLists.txt`
Build script for the `LLVMInterpreter` component library. It compiles `Execution.cpp`, `ExternalFunctions.cpp`, and `Interpreter.cpp`, depends on generated intrinsics (`intrinsics_gen`), links against `CodeGen`, `Core`, `ExecutionEngine`, and `Support`, and conditionally links `FFI::ffi` when `LLVM_ENABLE_FFI` is enabled. Integration-wise this is the switch that turns the interpreter into a pluggable execution engine; the `FFI` gate materially changes external-call capability.
