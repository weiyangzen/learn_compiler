# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-variable-templates_in_class.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-variable-templates_in_class.cpp`
Purpose: exhaustive class-scope variable-template test: legality of declarations, partial specializations, out-of-line definitions, explicit instantiations, const/constexpr requirements, member access, and dependent/template-keyword behavior. Important symbols are the many `right`/`Data` variable templates across nested classes and namespaces, plus later regression cases like `dependent_static_var_template::GH55872`. Dependencies are variable-template semantics, member template specialization rules, class template instantiation timing, and constant initialization. Integration role: this is core coverage for class-member variable templates, which are syntactically close to static data members but semantically much stricter. Risk/study note: several comments and `FIXME`s show areas where Clang’s behavior tracks implementation choices around late partial specializations and member-template interactions.
