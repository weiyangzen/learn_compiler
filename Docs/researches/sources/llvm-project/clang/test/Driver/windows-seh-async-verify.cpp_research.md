# Research: sources/llvm-project/clang/test/Driver/windows-seh-async-verify.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-seh-async-verify.cpp`
Verifies `-fasync-exceptions` / `/EHa` behavior: kept for native Windows x86_64, but ignored with warning for GNU Windows targets. Important because async-SEH support is mode- and toolchain-dependent.
