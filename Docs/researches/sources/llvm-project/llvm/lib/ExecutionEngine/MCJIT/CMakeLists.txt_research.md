# Research: sources/llvm-project/llvm/lib/ExecutionEngine/MCJIT/CMakeLists.txt

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/MCJIT/CMakeLists.txt`
Builds the `LLVMMCJIT` component from `MCJIT.cpp`, depending on generated intrinsics and linking against `Core`, `ExecutionEngine`, `Object`, `RuntimeDyld`, `Support`, and `Target`. This is the build-system entry for the legacy MC-based JIT implementation. Risks/study notes: no optional sources or platform gating are visible here; the component is intentionally small and self-contained.
