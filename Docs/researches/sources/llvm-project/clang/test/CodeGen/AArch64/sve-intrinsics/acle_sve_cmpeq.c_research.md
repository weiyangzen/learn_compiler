# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpeq.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpeq.c`
- Purpose: comprehensive equality-comparison regression covering integer, floating, scalar-splat (`_n_`), and “wide” comparison families.
- Important symbols/config: integer compares use `llvm.aarch64.sve.cmpeq.*`; floating compares use `fcmpeq.*`; non-8-bit predicate results require `convert.from.svbool` and `convert.to.svbool`; wide forms compare smaller lanes against `svint64_t`/scalar `int64_t`.
- Dependencies: `<arm_sve.h>`, LLVM compare intrinsics `cmpeq`, `fcmpeq`, `cmpeq.wide`, plus splat-building IR (`insertelement`/`shufflevector`).
- Integration role: this file validates several distinct frontend behaviors:
  - predicate narrowing/expansion around non-byte lanes,
  - scalar immediate splatting,
  - distinct floating vs integer opcode families,
  - wide compare routing to dedicated `*.wide` intrinsics.
- Risks: the file mixes many API families, so intrinsic signature changes could cause cascading failures; wide forms are semantically specialized and easy to mis-lower if builtin definitions drift.
- Study notes: the `wide` cases are the standout feature here; they show that not all scalar/vector compare overloads are simple splat rewrites, some select separate LLVM intrinsics.
