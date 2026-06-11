# Research: sources/llvm-project/clang/runtime/CMakeLists.txt

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/runtime/CMakeLists.txt`
- Purpose: orchestrates Clang runtime subprojects, primarily external `compiler-rt`.
- Important symbols/config: discovers `known_subdirs`, helper `get_ext_project_build_command`, external source root resolution for compiler-rt, `ExternalProject_Add(compiler-rt)`, custom targets for runtimes (`asan`, `tsan`, etc.) and test suites (`check-asan`, `check-compiler-rt`).
- Dependencies/integration: ties Clang build outputs (`clang`, `llvm-config`, resource dir helpers) into a separate compiler-rt configure/build/install flow.
- Risks/study notes: this file is build-system glue, not runtime logic. Incremental correctness is forced with `BUILD_ALWAYS 1`, and a lot of behavior is gated by `LLVM_BUILD_EXTERNAL_COMPILER_RT` and `LLVM_INCLUDE_TESTS`.
