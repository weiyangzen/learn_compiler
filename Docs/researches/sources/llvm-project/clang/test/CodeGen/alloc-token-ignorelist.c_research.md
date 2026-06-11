# Research: sources/llvm-project/clang/test/CodeGen/alloc-token-ignorelist.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-token-ignorelist.c`
Purpose: verifies alloc-token instrumentation respects ignorelists at both function and source-file granularity. Important symbols/config: `excluded_by_all`, `excluded_by_src`, `-fsanitize=alloc-token`, and comparison between direct `malloc` and `__alloc_token_malloc` calls under `CHECK-ALLOW/CHECK-FUN/CHECK-SRC`; integration is sanitizer instrumentation filtering. Risks/study notes: file and function matching must be independent and precise, otherwise instrumentation leaks into excluded regions or gets stripped too broadly.
