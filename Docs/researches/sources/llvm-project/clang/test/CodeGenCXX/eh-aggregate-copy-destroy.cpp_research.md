# Research: sources/llvm-project/clang/test/CodeGenCXX/eh-aggregate-copy-destroy.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/eh-aggregate-copy-destroy.cpp`

- Purpose: checks that partially copied aggregate members are destroyed correctly when a later member copy constructor throws.
- Important symbols/config: `ImplicitCopy` has user dtor but implicit copy; `ThrowCopy` throws from copy ctor; `Container` contains `ImplicitCopy b[2]` and `ThrowCopy c`.
- Dependencies/integration: exercises aggregate copy codegen, EH cleanup emission, and the difference between C++98 and C++11 destructor-call placement.
- Risks/study notes: the subtlety is that memcpy-able members still need destruction on unwind if construction of the full aggregate has started.
