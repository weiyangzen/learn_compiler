# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis.cpp`
Negative test that a certain synthesized copy-assignment symbol for `X` is not emitted. Types `B`, `M`, `N`, `Q`, and `X` create the context; the risk is over-emitting unnecessary out-of-line operators.
