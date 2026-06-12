# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/make/Makefile.rules

## Purpose

`Makefile.rules` is the shared makefile fragment used by LLDB test programs. It translates per-test variables such as `C_SOURCES`, `CXX_SOURCES`, `DYLIB_*_SOURCES`, `FRAMEWORK`, `ARCH`, `TRIPLE`, debug-info settings, and standard-library choices into concrete compile, link, dSYM, split-DWARF, dylib, and framework build rules.

## Important APIs and Data Structures

- Test-facing variables include `C_SOURCES`, `CXX_SOURCES`, `OBJC_SOURCES`, `OBJCXX_SOURCES`, `DYLIB_NAME`, `DYLIB_ONLY`, `FRAMEWORK`, `CFLAGS_EXTRAS`, `LD_EXTRAS`, `MAKE_DSYM`, `MAKE_DWO`, `MAKE_DWP`, `SPLIT_DEBUG_SYMBOLS`, `USE_LIBCPP`, `USE_LIBSTDCPP`, and `USE_SYSTEM_STDLIB`.
- Derived variables include `SRCDIR`, `BUILDDIR`, `LLDB_BASE_DIR`, `TRIPLE`, `ARCH`, `ARCH_CFLAGS`, `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, `OBJECTS`, `DYLIB_OBJECTS`, `DSYM`, `PREREQS`, and `DWOS`.
- Cross-platform command macros include `MKDIR_P`, `CP`, `CP_R`, `RM`, `RM_F`, `RM_RF`, `LN_SF`, and `ECHO_*`.
- Pattern rules compile `.c`, `.cpp`, `.m`, and `.mm` sources into `.o` with dependency files.

## Control Flow

Make includes this file from an individual test makefile. It first normalizes shell commands and host quirks, computes `TRIPLE` and `ARCH`, sets compiler/sysroot/debug flags, then appends platform-specific linker and standard-library options. It derives executable and dylib object lists from source variables, optionally creates precompiled headers, links executables and shared libraries, optionally generates dSYM or split-debug artifacts, includes generated `.d` dependency files, and exposes `all`, `dsym`, `clean`, and `print-%` targets.

## Dependencies

The rules require externally supplied test-harness variables such as `CC`, `CXX`, `CC_TYPE`, `HOST_OS`, `OS`, `LLDB_OBJ_ROOT`, tool paths like `DSYMUTIL`, `OBJCOPY`, `DWP`, and optional SDK or standard-library directories. Darwin paths rely on `xcrun`; Android builds include `Android.rules`; Windows builds depend on `cmd.exe` behavior and optional clang/lld driver modes.

## Integration Points

This file is the main build contract between dotest/lit and LLDB's C/C++ test fixtures. It injects LLDB headers, always includes `test_common.h` unless disabled, supports remote-friendly framework symlinks, and mirrors the compiler choice expected by Python builder code. It also carries test-specific knobs for modules, debug-info format replication, dylib-only tests, and generated dependency tracking.

## Risks

The file is highly platform-conditional; small variable changes can affect many test configurations. Linker flags intentionally inherit some compile-only flags, which is convenient but can produce noisy or unsupported linker invocations. The `clean` rule refuses to run outside the default `lldb-test-build.noindex` layout, so custom build directories may surprise users. Standard-library selection has mutual exclusions and fallback behavior that can silently switch to the system library.

## Test/Build Signals

Successful `make all` should produce `$(EXE)` and any requested `$(DSYM)`, dylib, framework, `.debug`, `.dwo`, or `.dwp` artifacts. `make print-CC print-CXX print-LDFLAGS` exposes derived variable state. Failures commonly appear as missing compiler variables, incompatible standard-library settings, SDK lookup errors, unresolved dylib links, or platform-specific codesign/dSYM/split-debug failures.
