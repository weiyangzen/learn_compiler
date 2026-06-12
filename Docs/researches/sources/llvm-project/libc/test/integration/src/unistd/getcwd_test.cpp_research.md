# Research: sources/llvm-project/libc/test/integration/src/unistd/getcwd_test.cpp

## Purpose
Integration test for `getcwd`, including caller-supplied and malloc-allocated buffer forms.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::getcwd`, `stat`, `errno`, fixed buffers, and allocation through `malloc`/`free`.

## Control flow
The test asks for cwd into a stack buffer, stats the returned path, checks error behavior for a too-small buffer, then asks `getcwd(nullptr, 0)` to allocate and validates/free the result.

## Dependencies
Depends on libc `getcwd`, `stat`, errno support, integration assertions, and C allocation.

## Integration points
Validates cwd string production against filesystem metadata and libc errno behavior.

## Risks
Results depend on the test process having a valid cwd and filesystem access; errno expectations can expose platform differences.

## Test/build signals
Passing requires non-null cwd buffers, successful `stat`, expected `ERANGE`-style failure for small storage, and clean allocated-buffer handling.
