# Research: sources/llvm-project/clang/test/FixIt/fixit-function-call.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-function-call.cpp`
Purpose: checks non-applied note-level fix-its for `*`/`&` argument mismatches and related conversions. Symbols/config: overloads `f0/f1/m`, base/derived `A/B/C`, `accept_void`. Deps/integration: overload resolution diagnostics plus note fix-it text. Risks/study: many “do not suggest” cases guard against unsafe dereference/addressing or access-control mistakes.
