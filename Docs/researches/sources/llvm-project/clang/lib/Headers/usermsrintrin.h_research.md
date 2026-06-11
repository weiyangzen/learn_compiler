# Research: sources/llvm-project/clang/lib/Headers/usermsrintrin.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/usermsrintrin.h`
Defines x86-64 USERMSR intrinsics through `<x86gprintrin.h>`. It provides `_urdmsr` and `_uwrmsr` as always-inline wrappers using `__target__("usermsr")` and corresponding builtins; integration role is direct privileged-instruction exposure for user-mode MSR access when the architecture feature is enabled. Risks/study notes: only present on `__x86_64__`, semantics depend on hardware/OS enablement not represented in the API, and misuse would surface at runtime, not compile time.
