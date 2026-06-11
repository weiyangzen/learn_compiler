# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/unaligned-symbols.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/unaligned-symbols.c`
- Purpose: tests `-target-feature +/-unaligned-symbols` handling for external symbol alignment on SystemZ.
- Important symbols/config: `ExtUnal`, `ExtExplAlign*`, and locally defined `Aligned*` variants cover scalars, arrays, structs, packed structs, nested arrays, and a weak symbol. `ALIGNED` vs `UNALIGN` prefixes verify whether externs drop from ABI alignment 2 to alignment 1.
- Dependencies/integration: emitted LLVM global declarations and load alignments are the API surface here. Weak symbol `Weaksym` is checked at load sites because link-time replacement can change actual alignment.
- Risks/study notes: the distinction is conservative and target-specific: only external/unresolved symbols may become unaligned under the feature, while TU-local or explicitly aligned entities should retain normal ABI alignment. Weak handling is the highest-risk corner.
