# Research: sources/llvm-project/clang/test/CIR/CodeGen/source-loc.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/source-loc.cpp`
Purpose: verifies lowering of `std::source_location::current()` defaults and builtins like `__builtin_LINE`, `__builtin_COLUMN`, `__builtin_FUNCTION`, `__builtin_FILE`, and `__builtin_FILE_NAME`. Important symbols are the synthesized `source_location::__impl` constants, string globals, and the per-callsite `.constant` objects passed to `current`. Integration role: this couples source-location capture to constant/global emission and builtin substitution. Risks/study notes: naming differs between CIR and OGCG, so the test is intentionally tolerant about exact suffix numbering while still checking structure.
