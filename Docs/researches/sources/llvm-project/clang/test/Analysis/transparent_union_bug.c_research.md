# Research: sources/llvm-project/clang/test/Analysis/transparent_union_bug.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/transparent_union_bug.c`
- `Purpose:` Crash/regression test for analyzing parameters declared with `__attribute__((transparent_union))`.
- `Key symbols/config:` `Alias` is a transparent union over `Struct *` and `long`; `foo`, `foobar`, and `foobaz` access `.ptr` or `.num` and end with `clang_analyzer_warnIfReached()`.
- `Dependencies/integration:` Runs under `core,debug.ExprInspection` on `x86_64-apple-darwin10`, so this is partly ABI-sensitive call lowering coverage.
- `Risks/study notes:` The important case is call-site conversion from `Struct *` or integer literals into the transparent union without analyzer crashes or lost reachability.
