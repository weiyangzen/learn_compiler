# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.elab/templateid.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.elab/templateid.cpp`
Purpose: ensures elaborated type specifiers with `simple-template-id` parse, but follow ordinary entity-kind rules rather than tag lookup magic. Important symbols: global `template<class> class Ident`, namespace `A` function template `Ident`, declarations `class Ident<int>`. Dependencies/integration: parser acceptance plus semantic rejection when the referred entity is a function template or wrong tag kind. Risks/study notes: concise parser/semantic boundary test.
