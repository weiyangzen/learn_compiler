# Research: sources/llvm-project/llvm/lib/Target/CMakeLists.txt

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CMakeLists.txt`
Purpose: top-level build orchestration for LLVM targets. Important configuration: appends common tablegen flags/deps, builds `LLVMTarget`, sets hidden visibility rules for non-shared builds, and iterates `LLVM_TARGETS_TO_BUILD` with `add_subdirectory(${t})`. Integration role: every per-target `CMakeLists.txt` here, including BPF and CSKY, plugs into this loop. Risk/study: comments note ordering constraints around target libraries and component name mapping.
