# Research: sources/llvm-project/clang/test/SemaCXX/qualified-id-lookup.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/qualified-id-lookup.cpp`
Regression coverage for namespace/type/function name collisions and qualified lookup into nested scopes, including defining methods outside the class and incomplete-type misuse inside a class definition. Key symbols are `Ns::f`, `Ns::Enumerator`, `N::f1` as both function and struct, `Undef`, and the later PR namespaces. Integration role is qualified lookup, overload declaration merging, and incomplete-type diagnostics; risk areas are same-name function/type coexistence and parser recovery near trailing invalid qualified-ids.
