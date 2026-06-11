# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/CMakeLists.txt

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/CMakeLists.txt`
Purpose: declares the `LLVMOrcShared` component library. It builds shared ORC support sources, exposes the shared header dir, depends on `intrinsics_gen`, links pthreads, and pulls in LLVM `Support`. Integration role: common utility layer reused by both JIT-side and target-process-side ORC code. Study note: this target is deliberately low-level; changes here ripple across EPC, bootstrap, and shared serialization code.
