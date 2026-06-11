# Research: sources/llvm-project/clang/test/CodeGen/X86/prefetchw-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/prefetchw-builtins.c`
Purpose: checks `_m_prefetch` and `_m_prefetchw` lower to `llvm.prefetch.p0` with the correct write-intent bit. Important detail is `_m_prefetch` using `(rw=0, locality=3, cachetype=1)` and `_m_prefetchw` using `(rw=1, locality=3, cachetype=1)`. Integration role: validates PRFCHW-family header wrappers map onto the generic LLVM prefetch interface. Risk/study note: unlike `prefetchi`, these are data-prefetch hints with cachetype `1`.
