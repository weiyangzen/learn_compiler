# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/CMakeLists.txt

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/CMakeLists.txt`
- Purpose: build definition for the `clangAnalysisFlowSensitive` library and its bundled HTML logger resources.
- Important configuration: library sources include CFG/dataflow/formula/solver/logger/value/transfer components; `LINK_LIBS` are `clangAnalysis`, `clangAST`, `clangASTMatchers`, `clangBasic`, and `clangLex`; `DEPENDS` includes generated resource target `clangAnalysisFlowSensitiveResources`.
- Resource pipeline: `add_custom_command` runs `utils/bundle_resources.py` with `Python3_EXECUTABLE` to generate `HTMLLogger.inc` from HTML/CSS/JS assets, and `clangAnalysisFlowSensitiveResources` depends on that output.
- Integration role: adds `Models` subdirectory, making this the top-level CMake entry for the flow-sensitive analysis subsystem.
- Risks: HTML logging build depends on Python and the bundling script/assets being present; generated resource target ordering matters for successful compilation.
- Study notes: useful for identifying compilation unit boundaries and logger resource generation, not for runtime semantics.
