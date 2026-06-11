# Research: sources/llvm-project/clang/test/Sema/ast-print.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/ast-print.c`
Purpose: regression suite for AST printing of many C constructs: function typedefs, anonymous structs, static/restrict array parameters, aligned typedefs, visibility attrs, GNU designators, empty compound literals, and enum availability/deprecation placement. Important symbols are `foo`, `arr`/`rarr`/`varr`/`rvarr`, `p`, `initializers`, and `EnumWithAttributes*`. Dependencies are `-ast-print`, `FileCheck`, and a second syntax-only verification pass over reprinted output. Integration role: ensures pretty-printing preserves semantics closely enough that reparsing re-emits expected warnings. Risks/study notes: attribute placement on enum tags versus variables is a central hazard here.
