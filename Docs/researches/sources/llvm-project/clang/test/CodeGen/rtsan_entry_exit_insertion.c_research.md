# Research: sources/llvm-project/clang/test/CodeGen/rtsan_entry_exit_insertion.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/rtsan_entry_exit_insertion.c`
Purpose: verifies instrumentation insertion for realtime sanitizer entry/exit hooks in a nonblocking function. Important symbol is `foo`; checks require `__rtsan_realtime_enter` at function entry and `__rtsan_realtime_exit` before every return. Dependencies are AArch64 Linux codegen with `-fsanitize=realtime`; integration role is pass-level correctness for control-flow instrumentation. Risk/study notes: missing exit hooks on some returns would corrupt sanitizer state.
