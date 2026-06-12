# Research: sources/llvm-project/libcxx/test/selftest/modules/no-modules.sh.cpp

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
- Observed lit directives: REQUIRES: stdlib=libc++ | RUN: echo "%{compile_flags}" | grep -v "std.pcm"; echo "%{compile_flags}" | grep -v "std.compat.pcm" | MODULE_DEPENDENCIES: .
- Passing or expected-failing lit status is the primary build signal for this selftest.
