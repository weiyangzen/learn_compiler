# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb2SizeReduction.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2SizeReduction.cpp`
Purpose: machine pass that shrinks eligible 32-bit Thumb2 instructions to 16-bit Thumb encodings for size, with CPSR- and hazard-aware legality checks.

Important symbols/configuration:
- Statistics: `NumNarrows`, `Num2Addrs`, `NumLdSts`.
- Hidden limits: `t2-reduce-limit`, `t2-reduce-limit2`, `t2-reduce-limit3`.
- `ReduceTable` drives opcode mapping, immediate limits, low-register constraints, predication/CPSR semantics, partial-flag behavior, and special-case handling.
- Main logic: `ReduceMBB`, `ReduceMI`, `ReduceTo2Addr`, `ReduceToNarrow`, `ReduceLoadStore`, `ReduceSpecial`, `VerifyPredAndCC`, `canAddPseudoFlagDep`.

Dependencies:
- Uses `Thumb2InstrInfo`, `ARMSubtarget`, postorder traversal, MC asm info, machine bundles, and function size-optimization flags.
- Maintains per-block CPSR-latency state through `BlockInfo`.

Integration role:
- Late machine-code size optimizer for Thumb2, respecting instruction predicates, IT blocks, flag liveness, prologue/epilogue constraints, and target quirks.
- Can also rewrite certain load/store multiple or post-indexed forms into smaller Thumb1-style encodings when semantics permit.

Risks:
- Table-driven but semantically dense: predication, optional CPSR defs, low-register-only forms, and writeback subtleties all interact.
- The partial-CPSR update avoidance heuristic is performance-sensitive, not just correctness-sensitive.
- Prologue/epilogue shrinking is suppressed when Windows CFI unwind requirements could be disturbed.

Study notes:
- `ReduceTable` is the key artifact; most pass behavior is encoded there.
- The pass is not purely size-driven; it deliberately avoids some shrinkings that would introduce harmful flag dependencies.
