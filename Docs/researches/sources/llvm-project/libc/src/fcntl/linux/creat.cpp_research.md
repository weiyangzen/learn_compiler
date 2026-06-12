# Research: sources/llvm-project/libc/src/fcntl/linux/creat.cpp

## Purpose
Implements the `creat` fcntl-family entrypoint.

## Important APIs/Data Structures
- Exported functions: `int creat(const char *path, int mode_flags)`.
- The important API is the namespace-scoped `creat` prototype or `LLVM_LIBC_FUNCTION` export, with variadic arguments for APIs that accept optional mode or command-specific parameters.

## Control Flow
Linux implementation flow normalizes variadic mode arguments where required, invokes the syscall wrapper, maps negative errors into `libc_errno`, and returns descriptor/status values. Headers contain only declarations.

## Dependencies
- Includes: `src/fcntl/creat.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `hdr/fcntl_macros.h`, `sys/syscall.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `LLVM_LIBC_FUNCTION`.

## Integration Points
The parent and Linux CMake manifests connect this file to platform-specific fcntl builds.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful compilation of the entrypoint object registered by the nearby CMake manifest.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
