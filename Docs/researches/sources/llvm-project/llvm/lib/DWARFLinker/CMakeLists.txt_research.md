# Research: sources/llvm-project/llvm/lib/DWARFLinker/CMakeLists.txt

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/CMakeLists.txt`
- Purpose: defines the base `LLVMDWARFLinker` component and includes `Classic` and `Parallel` subdirectories.
- Important symbols/config: sources `DWARFLinkerBase.cpp` and `Utils.cpp`; additional headers `${LLVM_MAIN_INCLUDE_DIR}/llvm/DWARFLinker`; depends on `intrinsics_gen`; links `BinaryFormat`, `CodeGen`, `DebugInfoDWARF`, `Object`, `Support`.
- Dependencies/integration: this is the shared DWARF linker layer on which variant implementations are built.
- Risks/study notes: presence of both Classic and Parallel sub-builds indicates split implementations behind common base utilities.
