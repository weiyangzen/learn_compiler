# Research: sources/llvm-project/clang/test/CodeGen/big-atomic-ops.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/big-atomic-ops.c`
Purpose: very broad IRGen coverage for C11 and GNU atomics, from scalar `load/store/rmw/cmpxchg` through lock-free queries, struct-sized library calls, initialization rules, and PCH serialization. Key symbols include `fi*`, `ff*`, `fp*`, `fc`, `fs*`, `lock_free`, `structAtomic*`, and `atomic_init_foo`. Integration role is core atomic lowering and fallback to libatomic for large objects; risk is high because it mixes ABI, builtin semantics, and exact IR instruction selection.
