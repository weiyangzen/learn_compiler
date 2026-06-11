# Research: sources/llvm-project/clang/test/CodeGenHipStdPar/unannotated-functions-get-emitted.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHipStdPar/unannotated-functions-get-emitted.cpp`
- Purpose: checks `--hipstdpar` changes emission of otherwise unannotated functions in device compilation.
- Key items: plain `extern "C" void foo`, device `bar`; `foo` absent without hipstdpar, present with it.
- Role/risk/study: captures a reachability/selection policy change in hipstdpar mode.
