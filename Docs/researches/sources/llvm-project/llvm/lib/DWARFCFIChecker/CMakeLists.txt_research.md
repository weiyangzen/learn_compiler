# Research: sources/llvm-project/llvm/lib/DWARFCFIChecker/CMakeLists.txt

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/CMakeLists.txt`
- Purpose: defines the `LLVMDWARFCFIChecker` component library.
- Important symbols/config: sources are `DWARFCFIAnalysis.cpp`, `DWARFCFIFunctionFrameAnalyzer.cpp`, `DWARFCFIFunctionFrameStreamer.cpp`, `DWARFCFIState.cpp`; additional headers point at `${LLVM_MAIN_INCLUDE_DIR}/llvm/MCA`; links `MC`, `DebugInfoDWARFLowLevel`, `Support`.
- Dependencies/integration: build file shows this checker sits at the MC/debug-unwind layer, not IR/codegen proper.
- Risks/study notes: MCA include path is notable; otherwise straightforward component assembly.
