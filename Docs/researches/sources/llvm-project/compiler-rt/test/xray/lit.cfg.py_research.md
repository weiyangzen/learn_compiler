# Research: sources/llvm-project/compiler-rt/test/xray/lit.cfg.py

## Purpose
Configures the compiler-rt XRay lit suite: source root, substitutions, compiler flags, XRay runtime link flags, suffixes, and platform support.

## Important APIs/Data Structures
Defines `clang_xray_cflags`, `clang_xray_cxxflags`, `build_invocation`, `%clang`, `%clangxx`, `%clang_xray`, `%clangxx_xray`, `%llvm_xray`, and `%xraylib` substitutions.

## Control Flow
The file derives flags from lit `config`, adds libc++ link/rpath flags when needed, installs substitutions, limits suffixes to `.c`/`.cpp`, marks unsupported OS/architectures, and adjusts `%run` for NetBSD.

## Dependencies
Depends on lit config fields such as `target_cflags`, `cxx_mode_flags`, `llvm_tools_dir`, `compiler_rt_libdir`, and `target_suffix`.

## Integration Points
All XRay tests in this subset use its substitutions and platform gating.

## Risks
String-built substitutions are sensitive to quoting and spacing; platform gating can accidentally hide or expose tests.

## Test/Build Signals
Lit success means substitutions resolve and unsupported platforms are filtered before test execution.
