# Research: sources/llvm-project/clang/test/Driver/darwin-infer-simulator-sdkroot.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-infer-simulator-sdkroot.c`
Purpose: checks SDKROOT-based inference of Darwin platform/environment for device vs simulator SDK names. Important symbols are inferred triples like `-apple-ios...-simulator` and linker min-version flags such as `-ios_simulator_version_min`; fixtures are temporary SDK directory names only. Role: guards SDK name parsing and arch-sensitive simulator inference. Risk: version/platform naming heuristics are easy to regress. Study: arm64 simulator cases are explicitly separated from x86_64.
