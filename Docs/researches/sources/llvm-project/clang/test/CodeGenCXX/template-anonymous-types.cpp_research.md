# Research: sources/llvm-project/clang/test/CodeGenCXX/template-anonymous-types.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-anonymous-types.cpp`
Ensures anonymous enum types inside the same class are still distinct template arguments and receive distinct manglings and class-template instantiations. The visible key symbols are `S::FOO`, `S::BAR`, `f(T)`, and `X<T>`. The risk is mangling/type-identity collapse for anonymous types.
