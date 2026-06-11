# Research: sources/llvm-project/clang/test/CodeGenCXX/fcheck-new.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/fcheck-new.cpp`

- Purpose: validates `-fcheck-new` inserts a null check before running a constructor for class allocations, but not for scalar `new int`.
- Important symbols/config: `A *test0()` and `int *test1()`.
- Dependencies/integration: covers front-end instrumentation of `new` expressions under `-fcheck-new`.
- Risks/study notes: the distinction is class construction side effects. Returning raw storage for `new int` needs no constructor guard.
