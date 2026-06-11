# Research: sources/llvm-project/clang/test/Modules/merge-class-definition-visibility.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-class-definition-visibility.cpp`
Purpose/role: checks that importing later merged definitions makes needed class definitions visible for template instantiation and object formation. Important symbols/configuration: includes `c.h`, defines `template<typename T> struct X`, aliases `XA = X<A>`, forward declares `B`, then includes `e.h`, instantiates `XA xa;` and defines `B b;`. Dependencies/integration: `%S/Inputs/merge-class-definition-visibility/modmap` and headers `b.h`/`d.h`/`e.h` are involved in merged definitions. Risks/study notes: canonical decl visibility after merge is distinct from parse merge itself.
