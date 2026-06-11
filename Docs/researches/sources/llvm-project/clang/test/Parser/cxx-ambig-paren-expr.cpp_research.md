# Research: sources/llvm-project/clang/test/Parser/cxx-ambig-paren-expr.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-ambig-paren-expr.cpp`
- Purpose: checks disambiguation of `(T())` between type-id casts and expressions, plus tentative parsing in conditions.
- Key items: `f()` exercises postfix `++`, `operator[]`, cast-vs-call behavior; `test(int)` uses `cls::type`, `ns::rec`, `::rec` inside `result(...).check()`.
- Role / risks / notes: depends on typedef/class lookup and operator grammar. Study the “parse only once” compound-literal warning and the special handling of empty parens / postfix `++`.
