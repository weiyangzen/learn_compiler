# Research: sources/llvm-project/clang/test/CodeGenCXX/speculative-vtt.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/speculative-vtt.cpp`
Regression test that constructing `new D` in a diamond-like template/virtual-base hierarchy does not force emission of unavailable or unwanted references to `B<int>::~B()` or construction vtables/VTT fragments. It guards a codegen path where speculative VTT usage could accidentally instantiate non-emitted pieces.
