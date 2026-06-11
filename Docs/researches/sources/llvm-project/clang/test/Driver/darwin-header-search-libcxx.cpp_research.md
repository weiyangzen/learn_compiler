# Research: sources/llvm-project/clang/test/Driver/darwin-header-search-libcxx.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-header-search-libcxx.cpp`
Purpose: Darwin driver regression test for libc++ include path selection. Key config is `-stdlib=libc++`, `-ccc-install-dir`, `-isysroot/--sysroot`, and `-nostdinc*`; it checks toolchain-vs-sysroot precedence, missing-path diagnostics, and default-to-libc++ behavior on Darwin. Dependencies are lit `RUN`, `FileCheck`, and `Inputs/*` fake SDK/toolchain trees. Role: pins cc1 `-internal-isystem` emission; risk is brittle path text and option-precedence coupling. Study: compare with Darwin header search logic and suppression flags.
