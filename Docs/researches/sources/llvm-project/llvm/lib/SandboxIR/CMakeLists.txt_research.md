# Research: sources/llvm-project/llvm/lib/SandboxIR/CMakeLists.txt

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/CMakeLists.txt`
Purpose: builds the `LLVMSandboxIR` component library from the SandboxIR wrapper implementation files. Important configuration: links against `Core`, `Support`, and `Analysis`, and exposes headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/Transforms/SandboxIR`.

Dependencies/integration: this is the build entry for the SandboxIR subsystem, indicating it sits on top of core LLVM IR plus analysis utilities. Study note: the component list shows `BasicBlock.cpp` and `Argument.cpp` are part of a broader wrapper graph including `Context`, `Instruction`, `Module`, and pass infrastructure.
