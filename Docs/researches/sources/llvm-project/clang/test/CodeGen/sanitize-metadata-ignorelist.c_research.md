# Research: sources/llvm-project/clang/test/CodeGen/sanitize-metadata-ignorelist.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-metadata-ignorelist.c`
Purpose: checks experimental sanitize metadata (`atomics`) and its ignorelist behavior for function- and source-based exclusions. Important symbols are `foo`, `bar`, global `y`, `!pcsections` metadata, and generated module ctors; `foo` is suppressed by `fun:foo`, while source-level suppression removes metadata from both functions and the module ctor. Dependencies are `-fexperimental-sanitize-metadata=atomics` and a dedicated metadata ignorelist flag; integration role is metadata emission policy rather than runtime instrumentation. Risk/study notes: source-level suppression is broader because it also stops covered/atomic registration globals from being emitted.
