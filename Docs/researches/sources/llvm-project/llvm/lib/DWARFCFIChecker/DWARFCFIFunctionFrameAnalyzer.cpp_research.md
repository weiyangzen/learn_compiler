# Research: sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIFunctionFrameAnalyzer.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIFunctionFrameAnalyzer.cpp`
- Purpose: thin frame-lifecycle adapter that owns a stack of `DWARFCFIAnalysis` instances and routes per-instruction/directive updates into the current frame analysis.
- Important symbols/config: `startFunctionFrame`, `emitInstructionAndDirectives`, `finishFunctionFrame`, and destructor assertion that all frames were closed.
- Dependencies/integration: depends on the surrounding receiver/streamer machinery to feed instructions and CFI directives in frame order.
- Risks/study notes: correctness is stack-discipline dependent; unmatched frame starts/ends trip assertions rather than recover.
