# Research: sources/llvm-project/cmake/Modules/GetToolchainDirs.cmake

## Purpose
This module computes target-specific library and Fortran module subdirectories matching Clang/Flang toolchain lookup behavior. It also contains shared logic adapted from compiler-rt for converting target triples and architectures into runtime directory names.

## Important APIs/data structures
- Functions: `get_toolchain_library_subdir`, `get_toolchain_fortran_module_subdir`, `get_toolchain_module_subdir`, `get_toolchain_os_dirname`, `get_runtimes_target_libdir_common`, and `get_toolchain_target_dirname`.
- Inputs include `APPLE`, `ANDROID`, `CMAKE_SYSTEM_NAME`, and `LLVM_TARGET_TRIPLE`.
- Returns paths through output variables in `PARENT_SCOPE`.

## Control flow
- Library subdir starts at `lib`, then appends Darwin OS dir on Apple or a target triple-derived dir elsewhere.
- Fortran module subdirs start at `finclude/flang` and append the target dirname.
- OS dirname lowercases `CMAKE_SYSTEM_NAME`, except Android maps to `linux`.
- Target-dir logic parses the LLVM target triple, normalizes i386-like names, and applies special cases for Android i386, amd64, sparc64, MIPS ABI suffixes, ARM hard/soft float, AMDGPU, and NVPTX.
- If `LLVM_TARGET_TRIPLE` lacks a dash, it returns an empty target component rather than failing.

## Dependencies
- Depends on target triple format conventions and Clang/Flang driver lookup behavior documented in comments.
- Shares behavior with compiler-rt runtime naming rules.

## Integration points
- Used by LLVM runtime and toolchain installation code to place libraries/modules where drivers search.
- Aligns build/install directories with `ToolChain::getRuntimePath`, `getCompilerRTPath`, and Flang intrinsic module lookup.

## Risks
- Comments note inconsistencies across driver lookup functions and compiler-rt CMake code; this helper intentionally chooses one scheme.
- Target triple parsing is string-based and can be wrong for novel triples.
- Returning an empty target dirname when no triple is set avoids compiler-rt breakage but can flatten install paths unexpectedly.

## Test/build signals
- Configure signal: computed subdirectories match expected triples on supported architectures.
- Build/install signal: Clang and Flang find installed runtimes/modules without extra flags.
