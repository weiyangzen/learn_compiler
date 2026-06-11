# Research: sources/llvm-project/clang/test/Analysis/allow-equality-of-stack-and-symbolic-ptr.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/allow-equality-of-stack-and-symbolic-ptr.c`
Purpose: regression that the analyzer must not rule out equality between a stack address and an unknown symbolic pointer; also checks `fgets` modeling can take the success branch. Key symbols/config: `opaque_function`, `fgets`, `clang_analyzer_warnIfReached`, POSIX simulator header, `core`, `unix.StdCLibraryFunctions`, `debug.ExprInspection`. Integration role: protects pointer-equality reasoning used by library summaries. Risk/study note: `test_local_not_leaked` explicitly documents a missed optimization rather than a bug.
