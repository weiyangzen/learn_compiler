# Research: sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-abspath.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-abspath.cpp`
Purpose: macOS-specific regression that libTooling can locate libc++ next to the compiler when the compile command uses an absolute compiler path. The mock `<mock_vector>` include is the probe. Risks/study: compiler-install-dir emulation for Darwin header lookup.
