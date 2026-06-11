# Research: sources/llvm-project/clang/test/SemaCXX/addr-label-in-coroutines.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/addr-label-in-coroutines.cpp`
Negative coroutine test prohibiting GNU address-of-label in coroutine bodies, including within nested coroutine lambdas. The dependency on `Inputs/std-coroutine.h` provides the coroutine scaffolding; risk is special-case Sema rejecting an extension only when coroutine lowering applies.
