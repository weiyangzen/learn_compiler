# Research: sources/llvm-project/libcxx/utils/build-at-commit

## Purpose
Checks out a minimal libc++ source subset at a specified commit, builds it, and installs it to a provided prefix.

## Important APIs/Data Structures
LIBCXX_REQUIRED_DIRECTORIES, directory_path, resolve_commit, checkout_subdirectories, build_libcxx, exists_in_commit, main.

## Control Flow
main resolves the commit, filters required directories that exist at that commit, creates temporary or user-provided source/build dirs, archives selected paths with git archive, extracts them, configures runtimes with CMake/Ninja, and builds install.

## Dependencies
Depends on git, tar, cmake, Ninja, Python subprocess/tempfile, and the monorepo paths listed in LIBCXX_REQUIRED_DIRECTORIES.

## Integration Points
Used by benchmark-historical and LNT run-benchmarks to build old libc++ revisions for benchmarking or bisection.

## Risks
The required directory list is explicitly best-effort and can fail for old commits. It builds only libcxx/libcxxabi and disables LLVM unwinder use.

## Test/Build Signals
Signals are CMake configure/build/install success and presence of installed headers/libs.
