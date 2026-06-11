# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/JumpThreading.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/JumpThreading.h`
Purpose: declares the main jump-threading implementation surface. Key symbols: `JumpThreadingPass`, extensive state (`TLI`, `TTI`, `LVI`, `AA`, `DTU`, `BFI`, `BPI`, loop-header tracking, unreachable set, duplication thresholds), many helper APIs for threading, unfolding selects, guard threading, and analysis management. Dependencies: value inference, CFG/profile analyses, domtree updater, value mapping. Integration: major CFG simplifier that duplicates blocks/threads edges while updating analyses and optionally using profile data. Risks/study notes: correctness/perf hinge on SSA updates, critical-edge handling, and analysis invalidation; the header shows this pass is stateful and nontrivial.
