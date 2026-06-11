# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-ctor-srcloc.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-ctor-srcloc.cpp`
Purpose: ensure alignment UBSan constructor instrumentation records real source locations and does not emit zero-initialized metadata blobs. `B` uses inherited constructors, an explicit delegating base-init `B::B() : A(1)`, and a block capture in `foo()`, with `SRCLOC` checks anchoring line/column pairs. Study note: this is about diagnostic metadata provenance, not runtime behavior.
