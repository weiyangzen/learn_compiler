# Research: sources/llvm-project/clang/test/DebugInfo/Generic/unique-internal-linkage-names-dwarf.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/unique-internal-linkage-names-dwarf.c`
Purpose: checks `-funique-internal-linkage-names` appends module-hash suffixes to internal C symbols and exposes them as `linkageName` in debug info. Important symbols are internal `glob`, `foo`, `bar`, and `baz`. Integration is symbol uniquing plus DWARF linkage-name emission; risk is mangling/hash format dependence.
