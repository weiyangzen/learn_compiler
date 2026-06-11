# Research: sources/llvm-project/clang/test/CodeGenCXX/block-inalloca.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/block-inalloca.cpp`
Windows/MSVC-specific block ABI regression for by-value parameter passing with `inalloca`. `struct S` has a copy ctor and global block `void (^b)(S) = ^(S) {};`; the check validates descriptor access through a packed temporary layout `<{ ptr, %struct.S, [3 x i8] }>`. This ties block invocation lowering to MSVC argument ABI; study note is the test is narrowly about descriptor placement, not helper generation.
