# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-copy-omission.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-copy-omission.cpp`
Purpose: validates guaranteed copy elision in C++17 and the remaining ABI behavior for trivial vs non-trivial aggregates. Important symbols are `A`, `B`, functions `g/h/i/j`, and checks around `sret`, absence of extra allocas/calls, and register passing for trivial `B`. Risk: sensitive to temporary materialization rules, destructor placement, and the special-case ABI for trivially copyable objects.
