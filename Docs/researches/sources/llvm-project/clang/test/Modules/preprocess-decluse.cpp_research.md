# Research: sources/llvm-project/clang/test/Modules/preprocess-decluse.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/preprocess-decluse.cpp`
Purpose: verifies `-E -frewrite-imports` preserves strict-decluse correctness. Important configuration is prebuilding `B`, compiling `Main`, rewriting imports to `rewrite.ii`, then recompiling the rewritten output. Integration role is proving preprocessing does not erase “direct use” constraints.
