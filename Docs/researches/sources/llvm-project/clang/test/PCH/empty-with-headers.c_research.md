# Research: sources/llvm-project/clang/test/PCH/empty-with-headers.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/empty-with-headers.c`
Purpose: checks that a TU otherwise empty except for a prefix header/PCH does not spuriously hit the empty-translation-unit rule, while the non-included path still errors. Important configuration is recursive self-include under macros `HEADER`/`INCLUDED`. Dependencies/integration: PCH include semantics and translation-unit emptiness diagnostics. Risk/study note: clever self-include structure exists solely to differentiate the cases.
