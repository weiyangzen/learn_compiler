# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_stnt1.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_stnt1.c`
- Purpose: non-temporal counterpart to `st1.c`, covering `svstnt1` and `svstnt1_vnum` multi-vector stores for the same major type families.
- Important symbols/config: same `SVE_ACLE_FUNC` and SME `ATTR` pattern as `st1.c`; covers x2/x4 integer, float, and `mfloat8` stores plus `vnum` forms.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.stnt1.pn.x{2,4}.*`; `llvm.vscale.i64()` and byte GEPs for vnum addressing.
- Integration role: ensures Clang selects the non-temporal PN-store intrinsic family rather than ordinary `st1`, while preserving the same scalable addressing rules.
- Risks: behavior distinction is purely intrinsic selection here; no cache-policy semantics can be validated at IR level. As in `st1.c`, floating `vnum` inputs are truncated via `fptosi`.
- Study notes: best studied alongside `st1.c`; the structure is nearly identical, making it easy to isolate the semantic delta as the `stnt1` intrinsic family selection.
