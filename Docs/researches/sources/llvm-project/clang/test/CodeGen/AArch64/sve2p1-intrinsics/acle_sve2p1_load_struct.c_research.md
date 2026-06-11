# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_load_struct.c

Source group: `group-005158-2f1cd344b52b`
Grouped report: `Docs/researches/groups/group-005158-2f1cd344b52b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_load_struct.c`
Purpose: CodeGen test for SVE2.1 structured load intrinsics `svld2q`, `svld3q`, `svld4q` and their `vnum` forms across scalar types, FP types, `bfloat16`, and `mfloat8`.

Important symbols/configuration:
- `SVE_ACLE_FUNC(...)` again abstracts overloaded vs non-overloaded names.
- `ATTR` selects `__arm_streaming_compatible` when both SME and SVE are enabled, otherwise `__arm_streaming` or empty.
- `RUN:` lines use `opt -p mem2reg,instcombine,tailcallelim` before FileCheck, so expected IR is post-simplification rather than raw frontend output.

Dependencies and lowering:
- Depends on `<arm_sve.h>` plus Clang/LLVM SVE builtins.
- Checks direct lowering to `@llvm.aarch64.sve.ld2q.sret.*`, `ld3q.sret.*`, and `ld4q.sret.*`.
- Narrower element widths reuse `svbool_t` directly; wider element widths explicitly check `llvm.aarch64.sve.convert.from.svbool.*` to produce lane-width-specific predicates.
- `vnum` forms check `llvm.vscale.i64`, byte-offset scaling via `shl ... 4`, `getelementptr i8`, then the struct-load intrinsic.

Integration role:
- Exercises the ABI-relevant tuple return path (`x2`, `x3`, `x4` aggregates) for new structured-load ACLE entry points.
- Ensures the frontend preserves correct predicate narrowing and tuple arity across C/C++ and SME streaming modes.

Risks/study notes:
- This is a high-value regression surface because tuple-return lowering, predicate conversion, and `vnum` address math all interact.
- Coverage is extensive for element types, but still only validates successful lowering, not semantic corner cases like alignment or out-of-range `vnum`.
- The test shows a consistent convention: `vnum` advances by whole 128-bit quad-sized chunks in bytes, independent of element type, while predicate shape is specialized per element width.
