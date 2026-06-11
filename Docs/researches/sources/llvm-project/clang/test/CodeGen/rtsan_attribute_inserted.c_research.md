# Research: sources/llvm-project/clang/test/CodeGen/rtsan_attribute_inserted.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/rtsan_attribute_inserted.c`
Purpose: checks that `-fsanitize=realtime` attaches the right IR function attributes for `[[clang::nonblocking]]` and `[[clang::blocking]]`. Important symbols are `process` and `spinlock`; checks look for `sanitize_realtime` versus `sanitize_realtime_blocking`. Dependencies are realtime sanitizer lowering and C++-style attributes in C mode; integration role is attribute plumbing from source annotations into IR. Risk/study notes: without the attribute tags, later passes/runtime cannot distinguish realtime-safe and blocking code paths.
