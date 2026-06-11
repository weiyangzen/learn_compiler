# Research: sources/llvm-project/clang/test/CodeGenCXX/template-anonymous-union-member-initializer.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-anonymous-union-member-initializer.cpp`
Minimal acceptance test that a template class can initialize an anonymous union member (`d`) in its constructor, and that a global instantiation `A<int> a0;` codegens. Its integration role is basic anonymous-union member handling inside templates.
