# Research: sources/llvm-project/libcxx/utils/ci/apple-install-libcxx.sh

## Purpose
Builds and installs Apple-configured libc++/libc++abi artifacts, including universal dylibs, headers, symbols, licenses, and static archives.

## Important APIs/Data Structures
CLI options --llvm-root, --build-dir, --install-dir, --symbols-dir, --architectures, --headers-only, --version; helper functions error, usage, realpath, step, universal_dylib.

## Control Flow
The script validates arguments, resolves paths, loops architectures to derive target triples, builds Apple shims, configures runtimes with Apple.cmake and test params, installs headers or libraries, lipo-combines dylibs/static archives, strips install dylibs, creates dSYM bundles, and copies headers/licenses.

## Dependencies
Depends on bash, xcrun clang/cmake/ninja/lipo/strip/dsymutil/libtool, Apple.cmake, libcxxabi shims.cpp, and Apple platform tools.

## Integration Points
Used by run-buildbot apple-configuration and related Apple release/test workflows.

## Risks
Target triple extraction is shell/clang-output sensitive. Universal creation assumes each architecture build produces matching artifact names. Root chown behavior differs by invocation user.

## Test/Build Signals
Signals are successful per-arch CMake builds, lipo outputs, installed headers/libs, and downstream Apple test runs.
