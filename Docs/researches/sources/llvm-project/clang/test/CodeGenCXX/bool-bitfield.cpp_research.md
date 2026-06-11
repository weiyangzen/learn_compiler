# Research: sources/llvm-project/clang/test/CodeGenCXX/bool-bitfield.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bool-bitfield.cpp`
Regression test for a past crash when assigning to a `bool : 1` bitfield inside an `if` condition. `func1` should lower to normal boolean control flow, and the check only requires a branch and return in emitted IR. It protects a narrow but common bool-bitfield assignment path.
