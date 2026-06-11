# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-scope.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-scope.cpp`
Purpose: tests whether definitions written with substituted alias arguments (`X<A<T, decltype(...)>...>`) are treated as members of the primary template or rejected, and how substitution failure behaves at use sites. Key symbols are `X<T...>::f/n`, alias `A`, and `g()`; integration is scope matching for out-of-class member definitions, with risk in treating substitution failure as SFINAE where it is not.
