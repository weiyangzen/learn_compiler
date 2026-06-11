# Research: sources/llvm-project/clang/test/CodeGen/sanitize-thread-disable.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-thread-disable.c`
Purpose: contrasts full TSan instrumentation, `no_sanitize("thread")`, and `disable_sanitizer_instrumentation` on ordinary and atomic loads. Important symbols are `instrumented1`, `no_false_positives1`, and `no_instrumentation1`; checks cover `__tsan_func_entry/exit`, `__tsan_read4`, and `__tsan_atomic32_load`. Dependencies are Linux x86_64 TSan lowering; integration role is to define suppression semantics where atomics and entry/exit remain in the “no false positives” case but disappear under full disablement. Risk/study notes: this mirrors the MSan pattern that `no_sanitize` is weaker than `disable_sanitizer_instrumentation`.
