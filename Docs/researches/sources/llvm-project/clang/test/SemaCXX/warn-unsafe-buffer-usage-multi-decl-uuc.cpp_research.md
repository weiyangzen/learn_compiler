# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-uuc.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-uuc.cpp`
Warning-only version of the UUC control-flow tests. It validates that assignments inside branches/conditions can still attach later unsafe accesses to the right variable and produce propagation notes. Integration role is CFG-sensitive warning reachability.
