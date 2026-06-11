# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-canonical-jump-tables.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-canonical-jump-tables.c`
- Purpose: verifies canonical jump table metadata/attributes for indirect-call CFI.
- Important symbols/configuration: compares plain cross-DSO `cfi-icall` against `-fsanitize-cfi-canonical-jump-tables`; also uses per-function `__attribute__((cfi_canonical_jump_table))`.
- Dependencies/integration: checks whether declaration `ext` retains `!type` metadata or becomes plain, whether function `g` gets `"cfi-canonical-jump-table"` attribute, and whether module flag `"CFI Canonical Jump Tables"` is `0` or `1`.
- Risks/study notes: the split between global mode and per-function attribute is the point; this is metadata/ABI surface, not runtime handler logic.
