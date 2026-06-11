# Research: sources/llvm-project/llvm/lib/CodeGen/UnreachableBlockElim.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/UnreachableBlockElim.cpp`
- Purpose: removes unreachable IR and machine basic blocks with minimal CFG cleanup, mainly as a pragmatic codegen-oriented pass rather than a full simplification framework.
- Key symbols: IR-level `UnreachableBlockElimLegacyPass` / `UnreachableBlockElimPass` delegate to `EliminateUnreachableBlocks`; machine-level logic lives in `UnreachableMachineBlockElim::run`.
- Important mechanics: machine pass marks reachable MBBs by DFS, detaches dead blocks from successors while updating `MachineLoopInfo`, `MachineDominatorTree`, and `MachinePostDominatorTree`, erases dead instructions/blocks, then prunes stale PHI operands and folds single-input PHIs either by register replacement or inserted `COPY`.
- Dependencies/integration: uses CFG traversal utilities plus machine analyses for dom/postdom/loops/frequency; returns preserved analyses after in-place maintenance, so it is intended as a cleanup pass that keeps downstream machine analyses usable.
- Risks/study notes: PHI cleanup mutates registers and may insert copies when regclass/subreg/undef constraints prevent direct replacement; call-side metadata cleanup is explicit via `eraseAdditionalCallInfo`; the descending PHI operand loop relies on LLVM’s `[def, val, mbb, ...]` operand layout.
