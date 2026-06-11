# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtnt.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtnt.c`
- Purpose: tests saturating narrow-top builtins `svqxtnt*`, where a preexisting narrow vector is updated with the narrowed result in the top half.
- Important symbols/config: same overloading macro and `+sve +sve2` `RUN:` setup as nearby narrowing tests.
- Dependencies and lowering: direct mapping to `llvm.aarch64.sve.sqxtnt.*` / `uqxtnt.*`; each builtin takes an existing narrow vector plus a wide source vector.
- Integration role: complements `qxtnb.c` by validating the “merge into destination” form rather than producing a fresh bottom-half-only result.
- Risks: operand position matters because the first operand is the destination/merge carrier, not a source to be narrowed.
- Study notes: compare with `qxtnb`: `qxtnb` returns a new narrowed vector, while `qxtnt` preserves/uses an incoming narrow vector and inserts the narrowed values into the top half.
