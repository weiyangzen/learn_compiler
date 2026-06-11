# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abalb.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abalb.c`
- Purpose: Tests widening absolute-difference-accumulate using bottom halves, `svabalb*`, across signed/unsigned widening chains.
- Important symbols/config: Functions widen `8->16`, `16->32`, `32->64`; `_n_` forms validate scalar broadcast of the narrower addend. FileCheck expects `llvm.aarch64.sve.sabalb/uabalb.*`.
- Dependencies/integration/risks/study notes: Coverage is specifically for bottom-half lane selection and widening result type formation. Good study note: result vector width in lanes halves as element width doubles. Risk is easy confusion with `abalt` sibling tests; this file is the “bottom half” path.
