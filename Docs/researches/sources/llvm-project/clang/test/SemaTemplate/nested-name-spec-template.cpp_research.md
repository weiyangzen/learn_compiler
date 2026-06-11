# Research: sources/llvm-project/clang/test/SemaTemplate/nested-name-spec-template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nested-name-spec-template.cpp`
Wide-ranging regression file for `template` in nested-name-specifiers, dependent template names, qualified function-template misuse, unresolved `using`, dependent transforms, and C++17 pack substitution. Important symbols include `M::template Promote<int>`, `N::template B<T>`, `has_xxx0_substitute<typename V::template xxx<>>`, `Y<X,int>`, `s<T>::template n<T>::*`, and `using typename A<T>::B`. Integration role is parser/Sema handling of `template` as a disambiguator in nested names; risk is high because many cases depend on exact syntactic classification.
