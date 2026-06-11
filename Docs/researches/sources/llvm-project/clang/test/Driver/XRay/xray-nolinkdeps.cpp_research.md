# Research: sources/llvm-project/clang/test/Driver/XRay/xray-nolinkdeps.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/XRay/xray-nolinkdeps.cpp`
Purpose: tests whether XRay runtime link dependencies are added by default and suppressed by `-fno-xray-link-deps` or `-shared`. Important check is presence/absence of whole-archive `clang_rt.xray`. Risk/study: link-time behavior only; compile-stage flags may still be enabled.
