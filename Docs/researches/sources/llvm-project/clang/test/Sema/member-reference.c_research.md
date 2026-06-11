# Research: sources/llvm-project/clang/test/Sema/member-reference.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/member-reference.c`
- Purpose: checks member access diagnostics and array-to-pointer decay with `->`.
- Key symbols: `struct simple`, `struct S`, functions `f`, `g`, `PR17762`.
- Integration/risk/study: `s[1]; s->i` is valid because arrays decay to pointers, while `c->i` on a plain struct value must diagnose with a fix-it hint toward `.`; good for studying Clang’s member-reference base-type checks.
