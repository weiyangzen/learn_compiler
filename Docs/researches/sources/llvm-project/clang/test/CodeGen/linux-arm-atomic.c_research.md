# Research: sources/llvm-project/clang/test/CodeGen/linux-arm-atomic.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/linux-arm-atomic.c`
Purpose: ensures `__atomic_fetch_add` on ARM/Thumb/Linux/FreeBSD lowers to IR `atomicrmw add ... acq_rel`. The only symbol is `exchange_and_add`. Dependencies are ARM triples and C11/GNU atomics lowering. Integration role: basic atomic ABI/IR contract regression. Risk: memory ordering is the key property; target differences should not affect this IR form.
