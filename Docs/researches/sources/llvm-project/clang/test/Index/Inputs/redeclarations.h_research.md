# Research: sources/llvm-project/clang/test/Index/Inputs/redeclarations.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/redeclarations.h`
C++ redeclaration/friend fixture with `class X`, templates `B`/`C`, and `class D` using `B<D, class A>` plus `friend struct C<A>;`. It stresses dependent friend and inline forward-declaration parsing in index tests.
