# Research: sources/llvm-project/clang/test/CodeGenCXX/stack-reuse-miscompile.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/stack-reuse-miscompile.cpp`
Regression for a lifetime-overlap bug in chained temporary construction on ARM C++03. The critical expression `T("[").concat(T(s)).str()` must keep three `T` temporaries alive through `str()`, and the checks explicitly require three allocas with overlapping lifetimes. Study note: the FIXME already marks one non-optimal lifetime-start placement, so this test is both a correctness guard and a hint about remaining optimization headroom.
