# Research: sources/llvm-project/llvm/cmake/modules/FindZ3.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/FindZ3.cmake`
- Purpose: finds Z3 headers/libs and best-effort determines the Z3 version for version-aware configuration.
- Important symbols/configuration: `Z3_INCLUDE_DIR`, `Z3_LIBRARIES`, `Z3_VERSION_STRING`, `Z3_FOUND`; helper `check_z3_version` compiles/runs a tiny program calling `Z3_get_version`.
- Dependencies/integration: optionally searches `${LLVM_Z3_INSTALL_DIR}` first, then defaults; uses `find_package(Threads)` because Z3 may need thread libs; falls back to parsing `z3_version.h` when cross-compiling.
- Risks/study notes: version detection degrades to `"0.0.0"` on failure, intentionally making downstream version checks fail conservatively. The script performs both explicit-path and default-path searches without guarding against overwriting earlier finds, so later `find_path/find_library` behavior is worth understanding if custom install dirs are used.
