# Research: sources/llvm-project/llvm/lib/ExecutionEngine/CMakeLists.txt

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/CMakeLists.txt`
- Purpose: build definition for the `LLVMExecutionEngine` component and its subdirectories.
- Important configuration: component sources are `ExecutionEngine.cpp`, `ExecutionEngineBindings.cpp`, `GDBRegistrationListener.cpp`, `SectionMemoryManager.cpp`, `TargetSelect.cpp`; it depends on `intrinsics_gen` and links against `Core`, `MC`, `Object`, `OrcTargetProcess`, `RuntimeDyld`, `Support`, `Target`, `TargetParser`.
- Conditional integration: shared-library builds link `LLVMRuntimeDyld` publicly; Intel JIT event support, OProfile, and Perf listeners are gated by `LLVM_USE_INTEL_JITEVENTS`, `LLVM_USE_OPROFILE`, and `LLVM_USE_PERF`.
- Integration role: assembles the classic ExecutionEngine stack plus subprojects `Interpreter`, `JITLink`, `MCJIT`, `Orc`, and `RuntimeDyld`.
- Risks: feature surface changes materially with CMake options; profiling/debug listeners are optional and split across subdirectories, so build configuration determines ABI/library availability.
