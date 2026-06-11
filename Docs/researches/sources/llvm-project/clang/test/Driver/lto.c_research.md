# Research: sources/llvm-project/clang/test/Driver/lto.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/lto.c`
Purpose: broad LTO driver regression suite: phase graph changes, temp-file suffixes, `-emit-llvm` linking rejection, LLVMgold use with bfd/gold, lld non-use of LLVMgold, optimization/debugger/global-isel/time-passes propagation, `-flto=auto/jobserver` normalization, and last-`-flto`-wins semantics. Integration role: central policy test for how Clang switches from native objects to LLVM bitcode and how link-time options are forwarded. Risk: this file is dense and cross-cuts compile, link, and plugin behavior, so it tends to catch broad regressions.
