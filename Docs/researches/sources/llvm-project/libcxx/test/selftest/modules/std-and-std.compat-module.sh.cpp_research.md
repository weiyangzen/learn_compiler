# Research: sources/llvm-project/libcxx/test/selftest/modules/std-and-std.compat-module.sh.cpp

## Purpose
Checks how libc++ lit translates requested standard-library module dependencies into `%{compile_flags}` entries.

## Important APIs/Data Structures
- Uses `MODULE_DEPENDENCIES` for `std`, `std.compat`, both modules, or no modules; shell `grep` checks expected `std.pcm` and `std.compat.pcm` substrings.

## Control Flow
- Lit computes compile flags for the module request, then RUN lines inspect the expanded `%{compile_flags}` text for presence or absence of module-file references.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Connects C++23 module test declarations to the compile command used by libc++ tests.

## Risks
- Compiler-specific module support, PCM path spelling, standard-mode gates, and Apple/GCC exceptions can make the tests sensitive to configuration.

## Test/Build Signals
- Observed lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; gcc | REQUIRES: stdlib=libc++ | XFAIL: has-no-cxx-module-support; apple-clang-17 | RUN: echo "%{compile_flags}" | grep -- "-fmodule-file=std=.*/std.pcm .*/std.pcm"; echo "%{compile_flags}" | grep -- "-fmodule-file=std.compat=.*/std.compat.pcm .*/std.compat.pcm" | MODULE_DEPENDENCIES: std std.compat | ADDITIONAL_COMPILE_FLAGS: -fno-modules.
- Passing or expected-failing lit status is the primary build signal for this selftest.
