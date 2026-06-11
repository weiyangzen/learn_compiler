# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-directed-rounding-constrained.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-directed-rounding-constrained.c`
- Purpose: Validates NEON directed-rounding intrinsics under unconstrained and strict FP-exception modes, at both IR and final assembly levels.
- Important symbols/config: Two functions, `test_vrndi_f32` and `test_vrndiq_f32`; multiple RUN lines cover Arm32/AArch64 IR and `llc` output; strict mode enabled via `-ffp-exception-behavior=strict` and `-fexperimental-strict-floating-point`.
- Dependencies: `<arm_neon.h>`; unconstrained IR uses `llvm.nearbyint.*`, constrained IR uses `llvm.experimental.constrained.nearbyint.*`; assembly checks expect `vrintr.f32` on Arm32 and `frinti` on AArch64.
- Integration role: Bridges frontend intrinsic lowering, middle-end constrained-FP representation, and backend opcode selection for the same semantic operation.
- Risks: This file focuses only on `vrndi`; other directed-rounding intrinsics are not covered. Backend assembly patterns are target- and canonicalization-sensitive.
- Study notes: This is the clearest file in the set for seeing how strict FP changes IR contract from ordinary math intrinsics to constrained intrinsics.
