# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-ignorelist.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-ignorelist.c`
Purpose: verifies when alignment-assumption sanitizer instrumentation is suppressed by `no_sanitize` attributes or volatile-qualified pointee rules. Important symbols/configuration: `baseline`, `ignorelist_0`, `ignorelist_1`, `dont_ignore_volatile_ptrs`, `ignore_volatiles`, `ignore_array_volatiles`. Dependencies/integration: interacts with UBSan ignorelist behavior and Clang’s policy around volatile accesses. Risks/study notes: the distinction between `void * volatile` and `volatile void *` is the main semantic detail being pinned down.
