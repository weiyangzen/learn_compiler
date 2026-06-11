# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-misc-constrained.c

Source group: `group-005109-ea40950039cd`
Grouped report: `Docs/researches/groups/group-005109-ea40950039cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-misc-constrained.c`
- Purpose: Confirms that strict floating-point exception mode changes NEON intrinsic lowering from ordinary LLVM math intrinsics to constrained FP intrinsics.
- Important symbols/configuration: dual `RUN` modes, one normal and one with `-ffp-exception-behavior=strict`; checks `vrndaq_f64`, `vrndpq_f64`, `vsqrtq_f32`, and `vsqrtq_f64`.
- Dependencies: `arm_neon.h`; `opt -passes=mem2reg,sroa` normalizes IR before FileCheck; constrained checks depend on `llvm.experimental.constrained.*` plus metadata like `!"fpexcept.strict"` and `!"round.tonearest"`.
- Integration role: Exercises the frontend decision point where the same Neon API must lower differently under strict FP semantics.
- Risks/study notes: Narrow scope by design; only a few FP ops are covered, so it is a focused regression test rather than broad policy coverage. Compare directly with `neon-misc.c` to see the unconstrained baseline.
