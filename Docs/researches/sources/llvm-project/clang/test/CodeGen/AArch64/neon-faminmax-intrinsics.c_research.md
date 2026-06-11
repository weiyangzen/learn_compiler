# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-faminmax-intrinsics.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-faminmax-intrinsics.c`
Purpose: validates newer `+faminmax` ACLE intrinsics `vamin*` and `vamax*` for half, float, and double vectors under `-O3`. Important symbols are the ten wrapper functions and the expected backend intrinsics `llvm.aarch64.neon.famin.*` / `llvm.aarch64.neon.famax.*`; unlike plain `fmin`/`fmax`, these remain explicit target intrinsics. Dependencies are `arm_neon.h`, AArch64 target registration, `+neon +faminmax`, and a second compile-only `-S -Werror -Wall` run that ensures the frontend accepts the intrinsics cleanly. Integration role: feature-gating and IR-lowering coverage for a specialized floating min/max extension. Risks/study notes: because these are target-specific semantic variants, this file is useful for distinguishing extension-only operations from generic LLVM FP min/max idioms; brittleness is low since checks are direct intrinsic calls.
