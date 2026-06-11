# Research: sources/llvm-project/clang/test/Sema/attr-mode-vector-types.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-mode-vector-types.c`
Purpose: validates `mode` combined with `vector_size` and deprecated vector-mode spellings. Important symbols are accepted `vec_t1`..`vec_t7`, `v8qi`, `v4sf`, and rejected complex/base-type mismatches like `vec_t8`..`vec_t12` plus unknown `V3QI`. Integration role: ensures mode selection remains coherent with vector element type rules and deprecation policy. Study note: some failures intentionally stack multiple diagnostics: unsupported mode plus base-type mismatch.
