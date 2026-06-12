# Research: sources/llvm-project/compiler-rt/cmake/base-config-ix.cmake

## Purpose
This base configuration file establishes compiler-rt's top-level build defaults, output/install directories, test compiler selection, core meta-targets, common header probes, Apple platform toggles, and the shared `test_targets` macro for architecture discovery.

## Important APIs/Data Structures
It defines custom targets `compiler-rt`, `install-compiler-rt`, and `install-compiler-rt-stripped`. Important cache variables include `COMPILER_RT_OUTPUT_DIR`, `COMPILER_RT_EXEC_OUTPUT_DIR`, `COMPILER_RT_INSTALL_PATH`, `COMPILER_RT_INSTALL_LIBRARY_DIR`, `COMPILER_RT_INSTALL_INCLUDE_DIR`, `COMPILER_RT_INSTALL_DATA_DIR`, `COMPILER_RT_INCLUDE_TESTS`, `COMPILER_RT_ENABLE_WERROR`, `COMPILER_RT_TEST_COMPILER`, and `COMPILER_RT_DEFAULT_TARGET_ONLY`. The major macro is `test_targets`.

## Control Flow
The file probes `unwind.h` and RPC/XDR headers, then chooses in-tree LLVM behavior if LLVM output directories and `PACKAGE_VERSION` exist. It sets install paths with or without per-target runtime directories, configures Apple sysroots and platform enablement, adjusts Windows library naming, and defines `test_targets` to populate `COMPILER_RT_SUPPORTED_ARCH` from the default target architecture and compiler checks.

## Dependencies
It includes `BuiltinTests`, CMake check modules, `GNUInstallDirs`, `GetClangResourceDir`, `ExtendPath`, and `CompilerRTDarwinUtils`. It relies on `CompilerRTUtils` helpers indirectly for architecture tests and list appends.

## Integration Points
All higher-level compiler-rt build configurations inherit these directories, test compiler settings, and platform flags. `builtin-config-ix.cmake`, `crt-config-ix.cmake`, and `config-ix.cmake` depend on `test_targets` and the install/output variables initialized here.

## Risks
This file owns global defaults, so cache values can change runtime layout across the whole build. The RPC/XDR requirement is conditional and can fatal out on AIX sanitizer builds. Apple SDK detection and `OSX_SYSROOT_FLAG` affect custom compile commands outside normal CMake target properties.

## Test/Build Signals
Configure signals include header-probe results, `Found OSX_SYSROOT`, iOS SDK warnings, and supported architecture messages from `test_targets`. Build signals include the top-level `compiler-rt` meta-target and installation meta-targets.
