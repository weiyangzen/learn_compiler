# Research: sources/llvm-project/clang/test/CodeGen/tsan-instrprof-atomic.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/tsan-instrprof-atomic.c`
Purpose: checks that atomic profile-update mode avoids plain loads that would undermine TSan-compatible instrumentation. `foo` is empty on purpose; the integration point is profile instrumentation under both `%clang_cc1` and driver paths, and the risk is non-atomic counter access surviving optimization.
