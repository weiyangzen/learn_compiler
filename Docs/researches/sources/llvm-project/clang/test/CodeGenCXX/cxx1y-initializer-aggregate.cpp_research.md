# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-initializer-aggregate.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-initializer-aggregate.cpp`
Purpose: validates C++14 aggregate/member-initializer codegen for globals and unions, including designated-style aggregate pieces, default member initializers, and dynamic initialization. Key types are `A`, `B`, `C`; checks distinguish constant initializers (`@b`, `@z`, `@n`) from runtime initialization of `a`, `c`, `x`, and `y`. Risk/study note: this file is sensitive to object layout offsets, union active-member selection, and whether initialization gets folded statically or emitted as runtime stores/calls.
