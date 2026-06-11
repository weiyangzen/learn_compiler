# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqsubq.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqsubq.c`
- Purpose: Checks saturating subtract lowering for MVE integer vectors, including signed/unsigned behavior, predicated forms, and scalar broadcast forms.
- Important symbols/config: `test_vqsubq_*`, `test_vqsubq_m_*`, `test_vqsubq_n_*`, `test_vqsubq_m_n_*`; `POLYMORPHIC` overload path; same MVE FP target setup as other files.
- Dependencies: `<arm_mve.h>`; scalar/vector saturation intrinsics `llvm.ssub.sat.*`, `llvm.usub.sat.*`; predicated lowering via `llvm.arm.mve.qsub.predicated.*` plus `llvm.arm.mve.pred.i2v.*`.
- Integration role: Confirms Clang selects signedness correctly, encoded in the `i32 0/1` mode operand for predicated `qsub`, and emits scalar splats for `_n_` interfaces.
- Risks: Coverage is sampled, not exhaustive: only a few widths/types per family are tested. Miscompiles in untested signed/unsigned width combinations would not be caught here.
- Study notes: Unpredicated integer saturation maps directly to generic LLVM sat-sub intrinsics, while predicated MVE forms use Arm-specific intrinsics with an explicit signedness flag.
