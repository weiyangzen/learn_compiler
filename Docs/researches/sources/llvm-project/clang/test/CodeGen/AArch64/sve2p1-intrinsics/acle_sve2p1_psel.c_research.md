# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_psel.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_psel.c`
- Purpose: tests `svpsel_lane_b{8,16,32,64}` predicate-select builtins with plain `svbool_t` inputs.
- Important symbols/config: `ATTR` handles SME streaming compatibility; each function adds a constant bias to `idx` before the call to prove runtime index propagation.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.psel.*`; `llvm.aarch64.sve.convert.from.svbool.*` for narrower predicate element widths.
- Integration role: ensures Clang chooses the correct width-specific `psel` intrinsic and converts secondary predicates when the logical lane size is wider than 8 bits.
- Risks: only positive-offset dynamic indices are checked; no constant-folding or bounds behavior is exercised.
- Study notes: `p1` always stays canonical `<vscale x 16 x i1>` in IR, while `p2` is width-narrowed for b16/b32/b64 forms.
