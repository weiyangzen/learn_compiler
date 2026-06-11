# Research: sources/llvm-project/clang/test/CIR/CodeGen/count-of.c

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/count-of.c`
- Purpose: checks C2y `_Countof` on array type expressions involving VLA dimensions.
- Important symbols/config: `-std=c2y`; one test expects constant `5` for `_Countof(int[5][size])`, another expects runtime `size` for `_Countof(int[size][size])`.
- Dependencies: C2y `_Countof` semantics and VLA type evaluation rules.
- Integration role: ensures CIR folds only the outer known bound when valid and preserves runtime dependence for fully variable bounds.
- Risks: small surface and a likely typo in comments/check variable names (`REET_ADDR` vs `RET_ADDR`) indicates some brittleness; no side-effectful bound expressions are tested.
- Study notes: the contrast between the two functions captures the semantic rule cleanly.
