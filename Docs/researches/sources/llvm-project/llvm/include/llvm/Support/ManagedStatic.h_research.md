# Research: sources/llvm-project/llvm/include/llvm/Support/ManagedStatic.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ManagedStatic.h`
Purpose: lazy, explicitly destructible global singleton wrapper used across LLVM. Important symbols: `ManagedStaticBase`, templated `ManagedStatic<C, Creator, Deleter>`, `object_creator`, `object_deleter`, `claim()`, and global `llvm_shutdown()` / `llvm_shutdown_obj`. Dependencies: `Compiler.h`, atomics, size types; conditional `LLVM_USE_CONSTEXPR_CTOR` workarounds for older MSVC behavior. Integration role: reduces startup cost and controls teardown order for global state in libraries/tools. Risks/study notes: process-global destruction is opt-in via `llvm_shutdown()`, so leaks are acceptable by design unless explicit teardown matters; thread-safety relies on atomic registration implementation not shown here; `claim()` transfers lifetime responsibility to caller.
