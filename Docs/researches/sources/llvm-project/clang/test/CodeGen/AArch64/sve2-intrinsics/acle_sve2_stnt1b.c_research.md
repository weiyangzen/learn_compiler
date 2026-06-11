# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1b.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1b.c`
- Purpose: Scatter non-temporal byte-store coverage, where wider input vectors are truncated before emission.
- Important symbols/config: Every function first emits `trunc` to `<... x i8>` and then selects the appropriate `stnt1.scatter` intrinsic family; scalar-base, vector-offset, and scalar-offset forms are all covered.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `stnt1` byte-scatter intrinsics, svbool conversion helpers.
- Integration role: Verifies Clang inserts narrowing-to-byte IR before calling the store intrinsic rather than requiring already-byte-typed source vectors.
- Risks: Only integer payloads are covered here; high bits are silently truncated by design, and the test does not assert user diagnostics around that API contract.
- Study notes: This file is best read alongside `stnt1h.c` and `stnt1w.c` to see how element-width truncation and index scaling vary by store width.
