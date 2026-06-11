# Research: sources/llvm-project/clang/test/CodeGen/thread_local.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thread_local.c`
Purpose: ensures C23 `thread_local` and `_Thread_local` are codegen-equivalent. `func` defines internal TLS statics and references extern TLS globals `k`/`l`; the important dependency is `llvm.threadlocal.address`, and the risk is keyword-specific lowering divergence.
