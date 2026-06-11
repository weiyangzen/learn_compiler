# Research: sources/llvm-project/clang/test/Analysis/virtualcall.h

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/virtualcall.h`
- `Purpose:` Header-side constructor virtual call used by the main virtual-call suite.
- `Key symbols/config:` `header::Z::Z()` calls `foo()` and expects an impure warning.
- `Dependencies/integration:` Included by `virtualcall.cpp`.
- `Risks/study notes:` Confirms diagnostics still work when the problematic call originates from a header.
