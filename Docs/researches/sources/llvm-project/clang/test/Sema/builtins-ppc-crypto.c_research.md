# Research: sources/llvm-project/clang/test/Sema/builtins-ppc-crypto.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-ppc-crypto.c`
Purpose: PowerPC crypto builtin range and constness checks for “future” CPUs. Important symbols are `__builtin_dmsha2hash`, `dmsha3hash`, `dmxxshapad`, and the SHA3/SHAKE padding builtins, each tested for out-of-range immediates and non-constant arguments using PPC vector/matrix-like types (`__dmr2048`, `__dmr1024`, `__vector_pair`). Dependencies/config: big- and little-endian PPC64 triples with `-target-cpu future`. Study note: this file is almost entirely immediate-operand validation rather than type matching.
