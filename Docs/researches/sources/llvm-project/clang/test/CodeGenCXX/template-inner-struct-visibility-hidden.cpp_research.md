# Research: sources/llvm-project/clang/test/CodeGenCXX/template-inner-struct-visibility-hidden.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-inner-struct-visibility-hidden.cpp`
Verifies that `-fvisibility=hidden` propagates through nested template structs, their methods, and a nested static data member. The expected symbols are hidden `weak_odr` globals/functions for `C<int>::Inner` and `Inner2`. Risk is visibility defaulting back to public on nested instantiated entities.
