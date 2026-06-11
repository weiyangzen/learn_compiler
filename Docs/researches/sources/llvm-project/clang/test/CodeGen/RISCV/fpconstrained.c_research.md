# Research: sources/llvm-project/clang/test/CodeGen/RISCV/fpconstrained.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/fpconstrained.c`
- Purpose: checks strict/precise/fast floating-point lowering on RISC-V for a simple addition under different frontend FP modes.
- Important symbols/config: globals `f0`, `f1`, `f2`; one function `foo`; `RUN` matrix covers strict rounding/exceptions, `ffp-contract=fast`, `ffast-math`, and `fexperimental-strict-floating-point`.
- Dependencies/integration: validates selection between plain `fadd` forms and `llvm.experimental.constrained.fadd.f32` with different rounding and exception metadata.
- Observed behavior: strict modes use constrained intrinsics with `round.dynamic` or `round.tonearest` and exception modes `strict`/`maytrap`; precise mode emits `fadd contract`; fast-math emits progressively broader fast-math flags.
- Risks/study notes: the file demonstrates frontend policy mapping, not RISC-V-specific instruction selection. The key study point is how the same source expression changes IR contract based on exception and rounding settings.
