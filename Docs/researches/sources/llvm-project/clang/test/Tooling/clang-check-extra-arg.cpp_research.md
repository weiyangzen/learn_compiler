# Research: sources/llvm-project/clang/test/Tooling/clang-check-extra-arg.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-extra-arg.cpp`
Purpose: validates `-extra-arg` and `-extra-arg-before` forwarding while ensuring stripped job-control flags do not trigger “argument unused” noise. It also regression-tests `-gsplit-dwarf`. Study note: tool argument surgery must preserve warnings but suppress spurious driver diagnostics.
