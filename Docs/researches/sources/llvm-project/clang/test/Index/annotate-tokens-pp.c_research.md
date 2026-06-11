# Research: sources/llvm-project/clang/test/Index/annotate-tokens-pp.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-tokens-pp.c`
Large preprocessor token-annotation regression spanning macro definitions/expansions, token pasting, nested macros, function bodies inside macro args, include guards, `__FILE__`, and conditional compilation. Important risk/study note: several `FIXME` checks document known limitations where closing `)` tokens are not annotated as macro expansions.
