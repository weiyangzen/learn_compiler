# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_store_struct.c

Source group: `group-005160-6488cb70d57b`
Grouped report: `Docs/researches/groups/group-005160-6488cb70d57b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_store_struct.c`
- Purpose: CodeGen coverage for structured SVE2.1 stores `svst2q`, `svst3q`, `svst4q` and their `_vnum` variants across integer, FP, `bf16`, and `mf8` tuple types.
- Important symbols/configuration: `SVE_ACLE_FUNC` selects overloaded vs non-overloaded spellings; `ATTR` becomes `__arm_streaming`, `__arm_streaming_compatible`, or empty depending on SME/SVE macros; `RUN` lines exercise SVE2.1, SME2.1, mixed SVE+SME, C/C++, and overloaded forms.
- Dependencies: `<arm_sve.h>`, LLVM intrinsics `llvm.aarch64.sve.st{2,3,4}q.*`, `llvm.vscale.i64`, predicate conversion intrinsics, `FileCheck`, and `opt`.
- Integration role: checks tuple-argument ABI coercion into multiple scalable vectors, correct predicate-width conversion for non-8-bit lanes, and `_vnum` address computation via byte stepping (`vscale << 4`, multiply by `vnum`, then `getelementptr i8`).
- Risks and study notes: tests are tied closely to current IR structure and may churn with ABI/optimizer changes; they do not probe memory semantics beyond emitted calls. Study this file for how q-structured stores keep a fixed byte stride for `_vnum` regardless of element type, and how streaming-mode attributes are expected to coexist with the same builtin lowering.
