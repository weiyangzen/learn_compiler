# Research: sources/llvm-project/clang/test/CodeGen/sanitize-thread-attr.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-thread-attr.cpp`
Purpose: tests `sanitize_thread` function attribute insertion under TSan, including template instantiations and generated global init functions, with suppression by `no_sanitize_thread`/`no_sanitize("thread")` or ignorelist. Important symbols are `NoTSAN1`-`NoTSAN3`, `TSANOk`, templates, `force_instance`, `global1`, `global2`, and `__cxx_global_var_init*`. Dependencies are TSan and source ignorelists; integration role is attribute plumbing rather than full instrumentation. Risk/study notes: global init functions are a critical corner because they are compiler-generated, not user-written.
