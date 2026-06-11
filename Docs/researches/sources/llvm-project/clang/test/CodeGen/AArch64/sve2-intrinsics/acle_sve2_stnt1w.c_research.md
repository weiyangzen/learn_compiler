# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1w.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1w.c`
- Purpose: Word-sized non-temporal scatter-store tests, focused on 64-bit source vectors truncated to 32-bit stored elements.
- Important symbols/config: Only 64-bit address-vector families appear here; payloads are truncated to `<... x i32>`; scalar index forms scale by `shl ... , 2`.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM word-scatter `stnt1` intrinsics, predicate conversion helpers.
- Integration role: Completes the byte/halfword/word store-width coverage and checks the frontend’s size-based offset scaling.
- Risks: No 32-bit base-vector forms are present in this visible subset; coverage is limited to the API variants shown.
- Study notes: The truncation plus `shl 2` pattern is the essential difference from `stnt1h.c` and `stnt1b.c`.
