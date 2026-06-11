# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-bitwise-ops.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-bitwise-ops.c`
Purpose: language-level operator coverage for bitwise operations on SVE vector types and predicates: `&`, `|`, `^`, and `~`. It checks that boolean vectors stay in predicate form while integer vectors lower to scalable-vector bitwise LLVM ops, with complement expressed as xor against all-ones.
Important symbols/config: simple wrappers over `<arm_sve.h>` types; RUN uses LLVM IR plus `sroa`; predicate complement expects `splat (i1 true)`. Integration role is to validate that Clang treats SVE vector typedefs like vector operands in normal C expressions. Risk/study note: there is no FP coverage here because bitwise ops are only exercised on predicate/integer SVE types.
