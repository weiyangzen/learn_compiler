# Research: sources/llvm-project/clang/test/CodeGen/constrained-math-builtins.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/constrained-math-builtins.c`
- Purpose: comprehensive coverage of constrained floating-point builtin lowering under strict exception semantics, plus constrained fused multiply-add formation when FP contraction is on.
- Important symbols/configuration: `#pragma float_control(except, on)`; large `foo(...)` exercises dozens of builtins across `float`, `double`, `x86_fp80`, `fp128`, and `_Float16`; `bar` checks constrained `fmuladd`.
- Dependencies/integration/risk/study notes: heavily depends on LLVM experimental constrained intrinsics and correct metadata (`round.tonearest`, `fpexcept.strict`); useful as a catalog of which builtins lower to intrinsics vs ordinary libcalls (`exp10*` stays external).
