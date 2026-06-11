# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtunb.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtunb.c`
- Purpose: tests signed-to-unsigned saturating narrow-bottom builtins `svqxtunb*`.
- Important symbols/config: standard ACLE overloading macro; `RUN:` lines require `+sve +sve2`; only three signed-source widths are covered.
- Dependencies and lowering: checks target `llvm.aarch64.sve.sqxtunb.*`, confirming signed input with unsigned narrowed output.
- Integration role: validates Clang’s handling of cross-signedness narrowing, which is distinct from plain signed or unsigned narrowing.
- Risks: signedness is the key failure mode; a mistaken unsigned-source or signed-result lowering would still look structurally similar.
- Study notes: result types are `svuint*` even though sources are `svint*`; this file is the bottom-half analogue of `qxtunt.c`.
