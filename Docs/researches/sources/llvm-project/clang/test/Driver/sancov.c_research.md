# Research: sources/llvm-project/clang/test/Driver/sancov.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sancov.c`
Purpose: ensures `-fsanitize-coverage=trace-pc-guard` actually produces sanitizer-coverage IR instrumentation. The only code symbol is `foo`, and the important observable is `_sancov_` in emitted LLVM IR across optimization and LTO modes; this integrates driver flag parsing with the SanitizerCoverage pass pipeline. Risk: it is intentionally shallow and only proves instrumentation presence, not exact coverage mode semantics.
