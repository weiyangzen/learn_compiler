# Research: sources/llvm-project/clang/test/TableGen/hlsl-intrinsics.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/hlsl-intrinsics.td`
Purpose: extensive backend test for HLSL intrinsic header emission, covering alias and inline generators. It defines numbered synthetic `HLSLBuiltin` records exercising overload expansion, vectors/matrices, `VaryingElemType`, `VaryingShape`, 16-bit availability macros/guards, inline bodies, detail functions, docs, and sorting. Risks/study: availability rules for half/int16 types and shape/type sorting are the main backend semantics here.
