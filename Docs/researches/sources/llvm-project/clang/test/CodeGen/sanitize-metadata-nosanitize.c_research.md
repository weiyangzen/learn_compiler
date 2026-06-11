# Research: sources/llvm-project/clang/test/CodeGen/sanitize-metadata-nosanitize.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-metadata-nosanitize.c`
Purpose: validates that experimental sanitize metadata survives `no_sanitize("thread")` and `no_sanitize("all")` but is removed by `disable_sanitizer_instrumentation`. Important symbols are `escape`, `normal_function`, `test_disable_sanitize_instrumentation`, `test_no_sanitize_thread`, and `test_no_sanitize_all`, plus `!pcsections` metadata nodes and generated metadata ctor/dtor globals. Dependencies are `-fexperimental-sanitize-metadata=covered,atomics,uar`; integration role is to define the boundary between “disable sanitizer instrumentation” and normal sanitizer suppression attributes for this metadata system. Risk/study notes: this file shows metadata is not treated as ordinary ThreadSanitizer instrumentation, which is easy to misunderstand.
