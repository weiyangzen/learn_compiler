# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d.c`
- Purpose: the main LoongArch LP64D ABI conformance test, covering scalar extension rules, struct/union passing and returns, complex numbers, variadics, and zero-size fields.
- Important symbols/integration: many representative structs/unions (`f16x*`, `f64x*`, mixed FP/int, big by-reference aggregates), `f_va_*` vararg functions, and comments that map directly to ABI clauses. Risk: extremely ABI-sensitive; key study points are unsigned-`int` sign extension, FAR-vs-GAR classification, by-reference thresholds beyond `2*GRLEN`, and how empty/zero-size fields are ignored.
