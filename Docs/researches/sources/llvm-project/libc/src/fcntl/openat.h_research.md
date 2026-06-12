# Research: sources/llvm-project/libc/src/fcntl/openat.h

## Purpose
Declares the `openat` fcntl-family entrypoint.

## Important APIs/Data Structures
- Declarations: `int openat(int dfd, const char *path, int flags, ...)`.
- The important API is the namespace-scoped `openat` prototype or `LLVM_LIBC_FUNCTION` export, with variadic arguments for APIs that accept optional mode or command-specific parameters.

## Control Flow
Linux implementation flow normalizes variadic mode arguments where required, invokes the syscall wrapper, maps negative errors into `libc_errno`, and returns descriptor/status values. Headers contain only declarations.

## Dependencies
- Includes: `hdr/fcntl_macros.h`, `src/__support/macros/config.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`.

## Integration Points
The parent and Linux CMake manifests connect this file to platform-specific fcntl builds.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
