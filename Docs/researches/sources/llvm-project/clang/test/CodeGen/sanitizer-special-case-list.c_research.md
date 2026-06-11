# Research: sources/llvm-project/clang/test/CodeGen/sanitizer-special-case-list.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitizer-special-case-list.c`
Purpose: checks that ignorelist sections can independently suppress UBSan overflow instrumentation and CFI icall checks. Important symbols are global `i`, function `overflow`, and function `cfi`; checks distinguish presence/absence of `__ubsan` calls and `llvm.type.test` depending on which external ignorelist file is used. Dependencies are unsigned-integer-overflow UBSan, CFI icall, and provided special-case-list inputs; integration role is per-sanitizer ignorelist dispatch. Risk/study notes: this is a compact but important test that one ignorelist rule set can disable some sanitizers without disabling others.
