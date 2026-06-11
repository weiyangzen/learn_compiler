# Research: sources/llvm-project/clang/test/SemaCXX/many-template-parameter-lists.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/many-template-parameter-lists.cpp`
- `Purpose / integration`: Invalid-but-important crash regression around excessive stacked template parameter lists and friend declarations naming not-yet-instantiated nested members.
- `Key points`: `X<T>::A<U>::B<V>::...::E<Y>::operator+=` is friended via six `template<>` prefixes, producing “not supported” plus instantiation errors. This guards semantic recovery when dependent nested members have not been instantiated yet.
