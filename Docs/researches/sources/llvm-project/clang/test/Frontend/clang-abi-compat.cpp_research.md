# Research: sources/llvm-project/clang/test/Frontend/clang-abi-compat.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/clang-abi-compat.cpp`
Purpose: validates accepted and rejected values for `-fclang-abi-compat`. Symbols/config: invalid strings/versions and valid `3.0`, `3.9`, `4`, `4.0`, `latest`. Deps/integration: option parser. Risks/study: strict value parsing prevents silently wrong ABI-selection behavior.
