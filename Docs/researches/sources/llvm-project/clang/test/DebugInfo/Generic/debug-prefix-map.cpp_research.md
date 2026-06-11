# Research: sources/llvm-project/clang/test/DebugInfo/Generic/debug-prefix-map.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-prefix-map.cpp`
Purpose: C++ companion to prefix-map tests, specifically ensuring preferred rewritten paths appear in synthesized unnamed-struct function names. Key symbol is global `new an` and the checked `DISubprogram(name: "(unnamed struct at ./UNLIKELY_PATH/empty...")`. Integration is source-location text generation for unnamed entities; risk is formatting drift.
