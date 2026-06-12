# Research: sources/llvm-project/libc/src/dirent/readdir.cpp

## Purpose
Implements the `readdir` directory stream entrypoint.

## Important APIs/Data Structures
- Exported functions: `struct ::dirent * readdir(::DIR * dir)`.
- The important API is the namespace-scoped `readdir` prototype or exported wrapper using `DIR`, file descriptors, or `struct dirent` as appropriate.

## Control Flow
Implementation flow is syscall/resource oriented: validate inputs, call the relevant Linux operation or stream helper, update `libc_errno` on failures, and return POSIX-style success or error values. Headers contain only the guarded declaration.

## Dependencies
- Includes: `readdir.h`, `src/__support/File/dir.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `dirent.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `LLVM_LIBC_FUNCTION`.

## Integration Points
`src/dirent/CMakeLists.txt` registers this file with public dirent types and low-level support.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful compilation of the entrypoint object registered by the nearby CMake manifest.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
