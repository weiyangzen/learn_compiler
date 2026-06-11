# Research: sources/llvm-project/llvm/lib/ExecutionEngine/OProfileJIT/CMakeLists.txt

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/OProfileJIT/CMakeLists.txt`
Builds the `LLVMOProfileJIT` component from the OProfile listener and wrapper sources, adding local include directories and linking `DebugInfoDWARF`, `Support`, `Object`, and `ExecutionEngine`. This is optional profiling integration rather than core JIT functionality. Risks/study notes: the build assumes `LLVM_OPROFILE_DIR` and parent-source includes are configured elsewhere.
