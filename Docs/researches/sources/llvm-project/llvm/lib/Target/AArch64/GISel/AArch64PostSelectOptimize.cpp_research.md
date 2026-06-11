# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PostSelectOptimize.cpp

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PostSelectOptimize.cpp`

Purpose: post-instruction-selection cleanup/peephole pass for the GlobalISel pipeline, operating on selected AArch64 instructions before the rest of codegen.

Important symbols/configuration:
- `runAArch64PostSelectOptimize(MachineFunction &MF)` drives two optimizations per basic block:
  - `optimizeNZCVDefs`
  - `doPeepholeOpts`
- `getNonFlagSettingVariant(...)` maps flag-setting arithmetic opcodes (`ADDS*`, `SUBS*`, `ADC/SBC` variants) to non-flag-setting forms.
- `foldSimpleCrossClassCopies(...)`: removes virtual-to-virtual cross-regclass copies by constraining regclasses where safe.
- `foldCopyDup(...)`: rewrites `COPY(GPR, DUP(FPR,...))` to `UMOV`.
- `optimizeNZCVDefs(...)`: backwards liveness walk on `NZCV`; converts dead flag-setting instructions to non-flag-setting variants or marks dead implicit defs.

Dependencies:
- Selected AArch64 opcodes and register classes.
- `LiveRegUnits`-style liveness reasoning over physical `NZCV`.
- Generic MIR utilities for constraining operand regclasses.

Integration role:
- Final cleanup immediately after selection, when target opcodes and physical flag semantics are visible.
- Helps later machine optimizations/CSE/peepholes by removing dead flag effects and redundant copies.

Risks:
- Flag liveness rewrites are correctness-critical; mishandling implicit `NZCV` defs/uses would silently miscompile.
- Regclass-constraining copy removal depends on register-class hierarchy assumptions and minimum-register-count heuristics.
- Peepholes are local and conservative; behavior is sensitive to selected opcode variants.

Study notes:
- This file is much smaller than the legalizer/combiner passes but high leverage for understanding post-select cleanup.
- `optimizeNZCVDefs` is the key routine; it shows how GlobalISel compensates for selector choices that overproduce flag-setting ops.
