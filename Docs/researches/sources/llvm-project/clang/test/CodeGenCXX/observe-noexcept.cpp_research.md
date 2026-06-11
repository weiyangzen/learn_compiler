# Research: sources/llvm-project/clang/test/CodeGenCXX/observe-noexcept.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/observe-noexcept.cpp`
Purpose: checks that OpenMP outlined regions preserve correct call form when terminate scopes/exceptions are active, especially for complex arithmetic and `noexcept` function pointers. Important symbols: `ffcomplex`, `foo`, `fnoexcp`, and the outlined region functions matched by `[[REGNAME*]]`; checks require plain `call`, not `invoke`, inside outlined bodies. Dependencies/integration: PowerPC64LE target, `-fopenmp`, exceptions enabled, and runtime calls such as `__kmpc_fork_call`/`__muldc3`; risks/study notes: guards against EH attribute leakage into OpenMP region codegen.
