# Research: sources/llvm-project/clang/test/SemaCXX/using-directive.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/using-directive.cpp`
- Purpose: tests `using namespace` semantics, ambiguity creation, lookup through aliases, extern "C++" interaction, and invalid templated using-directives.
- Important symbols/config: nested namespaces `A::B::C::E`, ambiguous variable/function/namespace lookups, class-scope rejection of `using namespace`, alias namespace `Alias`, and implicit `std` warnings.
- Dependencies/integration: transitive namespace lookup, hiding/ambiguity rules, scope restrictions, and recovery after invalid directives.
- Risks/study notes: unlike using-decls, using-directives affect lookup transitively and are a frequent source of ambiguity; this file makes those distinctions explicit.
