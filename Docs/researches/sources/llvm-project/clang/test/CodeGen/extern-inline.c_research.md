# Research: sources/llvm-project/clang/test/CodeGen/extern-inline.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/extern-inline.c`
Purpose: checks GNU89 `extern inline` semantics when later redefined, including static redefinition. Symbols `f`, `f2`, `g/g2`, `h/h2`; study note is callers should target the actual out-of-line definition, not the initial inline body.
