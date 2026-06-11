# Research: sources/llvm-project/clang/test/CodeGen/rtsan_no_attribute_sanitizer_disabled.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/rtsan_no_attribute_sanitizer_disabled.c`
Purpose: negative test proving `[[clang::nonblocking]]` and `[[clang::blocking]]` do not by themselves add realtime sanitizer attributes when `-fsanitize=realtime` is absent. Important symbols are `process` and `spinlock`; checks are purely `CHECK-NOT` on attribute names. Dependencies are plain IR emission; integration role is to keep source annotations inert unless the sanitizer is enabled. Risk/study notes: accidental always-on marking would leak sanitizer semantics into normal builds.
