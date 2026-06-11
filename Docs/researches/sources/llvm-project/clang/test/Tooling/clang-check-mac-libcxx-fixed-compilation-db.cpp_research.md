# Research: sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-fixed-compilation-db.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-fixed-compilation-db.cpp`
Purpose: same mock-libc++ regression, but via fixed compilation database / explicit tool invocation rather than JSON compile commands. `-ccc-install-dir` is passed to stabilize executable discovery on some BSDs. Integration role is header-search behavior under tooling entrypoints.
