# Research: sources/llvm-project/clang/test/CodeGen/sanitize-recover.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-recover.c`
Purpose: verifies recoverable versus aborting UBSan lowering, and partial recover configuration across multiple checks. Important symbols are `test`, `foo`, volatile globals `x/y/z`, and the configured sanitizers/recover set; checks distinguish calls to `__ubsan_handle_add_overflow` vs `_abort` variants and presence/absence of `unreachable`. Dependencies are UBSan overflow/null/object-size/alignment modes; integration role is runtime control-flow semantics for recoverability. Risk/study notes: partial recovery is subtle because different sanitizer checks in the same TU can lower differently.
