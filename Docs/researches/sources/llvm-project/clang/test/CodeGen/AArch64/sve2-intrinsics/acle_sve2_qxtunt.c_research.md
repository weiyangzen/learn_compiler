# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtunt.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtunt.c`
- Purpose: tests signed-to-unsigned saturating narrow-top builtins `svqxtunt*`.
- Important symbols/config: same `SVE_ACLE_FUNC` and `+sve +sve2` setup as other narrowing tests.
- Dependencies and lowering: checks direct calls to `llvm.aarch64.sve.sqxtunt.*`; functions take an unsigned narrow destination vector plus a signed wide source vector.
- Integration role: covers the top-half merge form of signed-to-unsigned narrowing, closing the matrix with `qxtunb.c`.
- Risks: both merge-operand placement and signed-to-unsigned semantics must stay correct; either can regress independently.
- Study notes: the first operand is already unsigned and narrow; the second is signed and wide; the intrinsic name encodes both saturation and unsigned result behavior.
