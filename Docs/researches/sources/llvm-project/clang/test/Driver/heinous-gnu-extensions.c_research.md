# Research: sources/llvm-project/clang/test/Driver/heinous-gnu-extensions.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/heinous-gnu-extensions.c`
Purpose: ensures `-fheinous-gnu-extensions` suppresses `invalid-gnu-asm-cast` as an error via `-Wno-error=invalid-gnu-asm-cast`. Integration role: option-to-diagnostic policy mapping. Risk/study note: tiny flag-plumbing regression only.
