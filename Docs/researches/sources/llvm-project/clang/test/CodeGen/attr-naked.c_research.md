# Research: sources/llvm-project/clang/test/CodeGen/attr-naked.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-naked.c`
Purpose: tests `naked` function emission, including implied `noinline`, coexistence with `always_inline`, no prolog/epilog generation, and skipped evaluation of variably modified parameters. Key symbols are `t1`..`t4` and attribute groups `[[NAKED_OPTNONE]]` / `[[NAKED]]`. Integration is ABI-sensitive prologue suppression; study note is that these checks intentionally look for `unreachable` and absence of `alloca`/`store`.
