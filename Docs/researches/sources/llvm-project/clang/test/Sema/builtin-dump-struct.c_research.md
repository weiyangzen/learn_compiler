# Research: sources/llvm-project/clang/test/Sema/builtin-dump-struct.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-dump-struct.c`
Purpose: tests `__builtin_dump_struct` argument validation and callable-printer signature compatibility. `invalid_uses` covers arity, non-struct first args, non-callable second args, and bad printer prototypes; `valid_uses` shows accepted function pointers, blocks, struct/union pointers, and permissive callable signatures. Integration role: protects a debugging builtin whose second argument is invoked with generated format strings.
