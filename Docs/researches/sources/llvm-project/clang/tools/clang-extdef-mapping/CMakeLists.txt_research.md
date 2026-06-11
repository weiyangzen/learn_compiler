# Research: sources/llvm-project/clang/tools/clang-extdef-mapping/CMakeLists.txt

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-extdef-mapping/CMakeLists.txt`
Purpose: build recipe for `clang-extdef-mapping`. Important symbols/config: links broad LLVM target metadata (`AllTargets*`, `${LLVM_TARGETS_TO_BUILD}`, `support`) plus Clang AST/frontend/tooling/CrossTU/serialization libraries. Dependencies/integration: this target is explicitly coupled to CrossTU indexing facilities, which matches the source tool’s job of emitting cross-TU definition maps. Risks/study notes: target breadth implies heavier linkage/startup than a minimal AST-only tool; CrossTU support is a hard dependency, not optional.
