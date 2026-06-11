# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA57.td

Source group: `group-006410-49506a3e3082`
Grouped report: `Docs/researches/groups/group-006410-49506a3e3082_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA57.td`
Defines the main Cortex-A57 scheduling model for an out-of-order superscalar core (`IssueWidth = 3`, `MicroOpBufferSize = 128`, `LoadLatency = 4`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`). It excludes newer extensions (`SVE`, `PA`, `SME`, `MTE`, `CSSC`, `MOPS`) and models A57’s typed execution pipelines (`A57UnitB`, `I`, `M`, `L`, `S`, `X`, `W`, with `A57UnitV` as a group of `X` and `W`).

This file’s core dependency is `include "AArch64SchedA57WriteRes.td"`, which provides the large library of `A57Write_*` resource combinations. It first establishes coarse generic mappings via `SchedAlias`, then specializes heavily with `InstRW` overrides for branches, EXTR idioms, crypto, vector load/store families, ASIMD integer/FP operations, and many scalar load/store/FP cases. A notable internal warning says `SchedAlias` entries create `WriteResourceID = 0`, which breaks `SchedReadAdvance` lookup, so the later `InstRW` refinements are not optional niceties; they are necessary for correctness of forwarding-sensitive modeling. Risks are the size and hand-maintained complexity of the override surface, and the possibility of omissions despite `CompleteModel = 1`. Study notes: read this file together with `AArch64SchedA57WriteRes.td`; the write-res file defines the vocabulary, while this file applies it to actual instruction classes.
