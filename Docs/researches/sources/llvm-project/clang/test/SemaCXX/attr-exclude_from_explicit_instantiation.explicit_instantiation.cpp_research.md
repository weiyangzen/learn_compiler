# Research: sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.explicit_instantiation.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.explicit_instantiation.cpp`
Purpose: ensures explicit instantiation of a class template does not instantiate excluded members/data/nested classes. `Foo<int>` is the accepted instantiation target, with bodies intentionally referencing `T::fail` to prove they would explode if instantiated. Integration role is instantiation-suppression semantics.
