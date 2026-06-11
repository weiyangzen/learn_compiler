# Research: sources/llvm-project/clang/test/CodeGen/callback_annotated.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/callback_annotated.c`
Purpose: tests manual `__attribute__((callback(...)))` annotations and the exact LLVM `!callback` metadata they produce on function definitions/declarations. Important symbols/configuration: brokers `broker0`..`broker5`, index-by-name and index-by-position forms, sentinel `-1`/`__` usage, and sample callees `VoidPtr2VoidPtr`/`ThreeInt2Int`. Dependencies/integration: metadata-only contract between Clang and LLVM analyses/optimizations that understand callback parameter relationships. Risks/study notes: the metadata encoding is positional and easy to misunderstand; this file is the best direct reference for how argument mapping is serialized.
