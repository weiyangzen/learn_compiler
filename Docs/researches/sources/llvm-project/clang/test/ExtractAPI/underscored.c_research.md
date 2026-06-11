# Research: sources/llvm-project/clang/test/ExtractAPI/underscored.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/underscored.c`
Filter test for underscored/internal-looking symbols. It expects `_HiddenGlobal`, `_HiddenRecord`, its member, and `_HIDDEN_MACRO` to be omitted, while exposed counterparts remain in output. Study note: this documents ExtractAPI’s default public-surface heuristic for leading underscores.
