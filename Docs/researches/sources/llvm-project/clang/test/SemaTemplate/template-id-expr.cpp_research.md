# Research: sources/llvm-project/clang/test/SemaTemplate/template-id-expr.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/template-id-expr.cpp`
Purpose: large regression suite for template-id expressions and the `template` disambiguator in dependent/non-dependent contexts. Key symbols are `isa`, `X0`, `Y0`/`Y1`/`Y2`, alias template `D`, and several PR namespaces about non-function templates. Risks/study: distinguishes real template-ids from lookalikes, enforces “use `template`” only where needed, and stress-tests diagnostics when a dependent name instantiates to the wrong entity kind.
