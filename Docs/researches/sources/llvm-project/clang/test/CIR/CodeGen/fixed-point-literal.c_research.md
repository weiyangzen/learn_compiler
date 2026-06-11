# Research: sources/llvm-project/clang/test/CIR/CodeGen/fixed-point-literal.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/fixed-point-literal.c`
Checks frontend encoding of fixed-point literals under `-ffixed-point`, using exact scaled integer constants for `_Fract` and `_Accum` families, signed/unsigned and width variants. `_Sat` coverage is intentionally limited to type/alloca shape because CIR lacks `FixedPointCast`; that missing feature is the main visible gap.
