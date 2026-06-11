# Research: sources/llvm-project/clang/test/CodeGen/sanitize-memory-disable.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-memory-disable.c`
Purpose: contrasts full MSan/KMSAN instrumentation, `no_sanitize("memory"/"kernel-memory")`, and `disable_sanitizer_instrumentation`. Important symbols are `instrumented1`, `no_false_positives1`, and `no_instrumentation1`; checks look for poisoning/unpoisoning of allocas, retval shadow handling, and total absence of hooks in the disabled case. Dependencies are MemorySanitizer/KernelMemorySanitizer and optional `-fno-sanitize-memory-param-retval`; integration role is precise suppression semantics for memory sanitizers. Risk/study notes: the middle case intentionally keeps some instrumentation to avoid false positives, so it is not equivalent to full disablement.
