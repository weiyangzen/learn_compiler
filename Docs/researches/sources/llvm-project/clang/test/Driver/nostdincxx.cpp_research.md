# Research: sources/llvm-project/clang/test/Driver/nostdincxx.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nostdincxx.cpp`
- Purpose: validates that standard C++ include suppression flags actually remove `<vector>`.
- Important configuration: `-nostdinc`, `-nostdinc++`, `-nostdlibinc`; also checks these options are claimed, not warned unused, on unknown GNU and RISC-V ELF targets.
- Dependencies/integration: include-path construction for C++.
- Risks/study notes: unsupported on MSVC/PS4/PS5 because their C and C++ headers are colocated.
