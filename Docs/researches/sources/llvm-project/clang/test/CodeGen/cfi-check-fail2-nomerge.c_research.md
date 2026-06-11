# Research: sources/llvm-project/clang/test/CodeGen/cfi-check-fail2-nomerge.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail2-nomerge.c`
- Purpose: tests `__cfi_check_fail` generation when only `cfi-vcall` is enabled, with and without merge mode at O3.
- Important symbols/configuration: only `-fsanitize=cfi-vcall`, plus optional `-fsanitize-merge=cfi-vcall`.
- Dependencies/integration: validates that only kind `0` routes to `__ubsan_handle_cfi_check_fail_abort`; all other kinds trap immediately, and optimized `caller` has no extra CFI check because only vcall sanitizer is active.
- Risks/study notes: useful for isolating the reduced failure matrix; the absence of icall instrumentation in `caller` is intentional and central to the test.
