# Research: sources/llvm-project/clang/test/SemaCXX/warn-pure-virtual-kext.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-pure-virtual-kext.cpp`
Purpose: Apple-kext-specific variant where qualified calls like `A::f()` are treated as virtual under `-fapple-kext`. Dependencies are the same pure-virtual machinery as above, but the integration role is target-mode semantic change, making this an ABI/platform-policy regression test.
