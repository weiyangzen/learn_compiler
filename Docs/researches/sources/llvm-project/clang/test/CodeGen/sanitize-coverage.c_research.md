# Research: sources/llvm-project/clang/test/CodeGen/sanitize-coverage.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-coverage.c`
Purpose: general sanitizer-coverage interaction matrix across ASan, Bounds, MSan, TSan, UBSan, KCFI, and CFI, including `no_sanitize` suppressions. Important symbols are `foo`, `always_inlined_fn`, `test_no_sanitize_*`, global `x`, and function pointer `f`; checks distinguish coverage callbacks from other sanitizer hooks and ensure opt-outs are scoped correctly. Dependencies are many sanitizer modes plus LTO/visibility setup for CFI; integration role is to prove coverage instrumentation composes correctly with other sanitizers and per-function suppression attributes. Risk/study notes: mixed instrumentation is an easy source of accidental over-suppression or duplicate hooks, especially around always-inline functions and indirect calls.
