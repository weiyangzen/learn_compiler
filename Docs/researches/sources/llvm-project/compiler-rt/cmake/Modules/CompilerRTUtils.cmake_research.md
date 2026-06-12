# Research: sources/llvm-project/compiler-rt/cmake/Modules/CompilerRTUtils.cmake

## Purpose
This is the common CMake utility module for compiler-rt. It provides list manipulation, target-architecture probing, source-root discovery, LLVM configuration loading, default target triple construction, runtime install/output path helpers, source-list processing, install target creation, and security-warning flag assembly.

## Important APIs/Data Structures
Key APIs include `set_target_compile_flags`, `set_target_link_flags`, `pythonize_bool`, `append_list_if`, `append_string_if`, `append_rtti_flag`, `list_intersect`, `list_replace`, `filter_available_targets`, `add_default_target_arch`, `check_compile_definition`, `test_target_arch`, `detect_target_arch`, `get_compiler_rt_root_source_dir`, `load_llvm_config`, `construct_compiler_rt_default_triple`, `filter_builtin_sources`, `get_compiler_rt_target`, `get_compiler_rt_install_dir`, `get_compiler_rt_output_dir`, `compiler_rt_process_sources`, `add_compiler_rt_install_targets`, and `add_security_warnings`. Shared state includes `COMPILER_RT_SUPPORTED_ARCH`, `CAN_TARGET_<arch>`, `TARGET_<arch>_CFLAGS`, and `COMPILER_RT_DEFAULT_TARGET_TRIPLE`.

## Control Flow
Architecture support flows from compile-symbol checks and `try_compile` through `test_target_arch`, then `filter_available_targets` intersects supported lists. LLVM setup flows through source-root inference, `find_package(LLVM)`, and fallback mocking if needed. Target triple setup normalizes Clang triples, detects GPU builds, optionally finds `llvm-gpu-loader`, and records whether the user supplied an explicit default target.

## Dependencies
It includes `CMakePushCheckState`, `CheckSymbolExists`, and `GetToolchainDirs`. It relies on CMake compiler checks, LLVM CMake package variables, LLVM source-tree layout, and runtime directory helper functions such as `get_runtimes_target_libdir_common`.

## Integration Points
Nearly every compiler-rt CMake configuration file uses this module. Builtins, CRT, sanitizer, profile, ORC, and test builds consume its architecture lists, path helpers, and install-target wiring.

## Risks
Because this file owns global CMake variables, small changes can affect all runtimes. Triple normalization and architecture detection are platform-sensitive. `filter_builtin_sources` assumes a source layout convention where subdirectory implementations supersede top-level generic files. Install-target creation has a possible variable mismatch around `ARG_PARENT_TARGET` versus `LIB_PARENT_TARGET`, which makes parent wiring worth auditing before reuse.

## Test/Build Signals
Signals include configure messages for `LLVM_MAIN_SRC_DIR`, normalized target triples, `CAN_TARGET_<arch>` results, supported-architecture lists, and generated install targets. Failures often appear during configure, before normal compilation starts.
