# Research: sources/llvm-project/clang/test/Preprocessor/hash_builtin.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/hash_builtin.cpp`
Purpose: tests `__has_builtin` on AMDGCN versus SPIR-V AMDGCN-like targets for backend builtins. Important symbols/configuration: `__builtin_amdgcn_s_memtime`, `__builtin_amdgcn_mov_dpp8`. Dependencies: target builtin tables for different triples. Integration role: ensures builtin exposure follows actual target backend support, not just architecture family names. Risks: backend builtin enablement changes can shift expected results. Study notes: SPIR-V AMDGCN exposes more builtins here than raw gfx906.
