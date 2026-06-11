# Research: sources/llvm-project/llvm/lib/CodeGen/ShrinkWrap.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ShrinkWrap.cpp`
Purpose: analyzes machine CFGs to move prologue/epilogue insertion away from entry/exit when safe and profitable.

Important symbols/config:
- `ShrinkWrapImpl` tracks `Save`/`Restore` candidate blocks plus analyses (`MDT`, `MPDT`, `MBFI`, `MLI`, `ORE`).
- `EnableShrinkWrapOpt` and `EnablePostShrinkWrapOpt` gate base and restore-splitting behavior.
- `useOrDefCSROrFI`: central classifier for instructions that force frame setup coverage; checks callee-saved regs, stack/frame pointer usage, frame indices, frame setup/destroy pseudos, indirect stack accesses.
- `updateSaveRestorePoints`: incrementally widens candidates to dominate/postdominate dirty blocks and pushes them out of loops.
- `performShrinkWrapping`: scans blocks in reverse postorder, rejects EH funclets/irreducible CFG issues, then frequency/target-validity adjusts candidates.
- `postShrinkWrapping`: optional CFG mutation that splits restore blocks to isolate dirty predecessors and shrink the save point further.

Dependencies/integration:
- Machine pass consuming dominance, post-dominance, loop, block frequency, register scavenging, target frame lowering, and optimization remark infrastructure.
- Writes chosen save/restore points into `MachineFrameInfo`.
- Legacy and new PM entrypoints exist; new PM always returns `PreservedAnalyses::all()` despite mutating `MachineFrameInfo`.

Risks:
- Safety relies on conservative heuristics rather than full dataflow; false positives are acceptable only if they prevent optimization, not misplace save/restore.
- Loop handling is intentionally conservative; irreducible CFGs and EH funclets bail out.
- Restore splitting mutates CFG and recalculates dom/postdom trees; incorrect predecessor rewriting would be structurally dangerous.
- Sanitizers and Windows CFI explicitly disable shrink wrapping in `isShrinkWrapEnabled`.

Study notes:
- The core invariant is balanced execution ordering: every path from `Save` reaches `Restore` before another `Save`, and vice versa.
- `useOrDefCSROrFI` is the function to study first; it defines what “frame-related operation” means for the whole pass.
- `postShrinkWrapping` is a second-stage optimization layered on top of an already valid or entry/return-based baseline.
