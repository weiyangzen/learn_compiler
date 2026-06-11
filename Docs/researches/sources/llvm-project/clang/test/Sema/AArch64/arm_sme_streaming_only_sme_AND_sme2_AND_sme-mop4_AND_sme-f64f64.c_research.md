# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f64f64.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f64f64.c`
This file checks ZA64 double-precision `mop4` builtins gated by `+sme-f64f64` in addition to SME/SME2/`mop4`. Symbols include `svmop4a_*_za64_f64_f64`, `svmop4s_*_za64_f64_f64`, and the overloaded `svmop4a_za64`/`svmop4s_za64` entry points. As elsewhere, only a true `__arm_streaming` function is allowed to call them; plain and streaming-compatible functions are annotated with expected `streaming-guard-error`s. Integration role is to pin Clang’s per-feature builtin availability and streaming-context enforcement for FP64 accumulator forms. Risk is limited coverage of overload ambiguities because every call uses already-matching operand shapes.
