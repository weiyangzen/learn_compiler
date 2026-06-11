# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/CMakeLists.txt

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/CMakeLists.txt`
- Purpose: builds the example plugin module.
- Important symbols/config: `add_llvm_library(SSAFExamplePlugin MODULE BUILDTREE_ONLY ...)`, sources `TagsAnalysis.cpp`, `PairsAnalysis.cpp`, `TagsPairsAnalysis.cpp`, `PLUGIN_TOOL clang-ssaf-format`, and include-path-only dependency on `clangScalableStaticAnalysisFrameworkCore`.
- Dependencies: LLVM/Clang plugin build machinery and the host tool’s exported symbols.
- Integration role: demonstrates the intended plugin packaging model for out-of-tree or optional SSAF analyses.
- Risks: intentionally no static link deps; plugin loadability depends on host tool already providing all referenced SSAF/LLVM symbols.
- Study notes: comments reinforce the same “never statically link LLVM into plugins” rule as the parent `CMakeLists.txt`.
