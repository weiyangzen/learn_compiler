# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.syn/incompatible_with_stdatomic.verify.cpp

## Purpose
Ensures libc++ emits a clear diagnostic before C++23 when `<atomic>` is included after `<stdatomic.h>`.

## Important APIs/Data Structures
Uses header inclusion order plus an `expected-error` annotation for the incompatibility diagnostic.

## Control Flow
The file includes `<stdatomic.h>` then `<atomic>` and expects an error explaining that the mix is incompatible before C++23.

## Dependencies
Requires one of C++03 through C++20, excludes no-thread configurations, and XFAILs clang modules builds where the diagnostic is not emitted. Extra verify flags ignore secondary weird errors.

## Integration Points
Protects the user-facing failure mode for mixed C and C++ atomic headers before C++23.

## Risks
The test intentionally accepts other ignored diagnostics, so it only pins the presence of the primary helpful error.

## Test/Build Signals
Clang verify must observe the `<atomic> is incompatible with <stdatomic.h> before C++23` error.
