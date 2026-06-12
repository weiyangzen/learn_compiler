# Research: sources/llvm-project/libc/test/integration/startup/linux/tls_test.cpp

## Purpose
Linux startup test for thread-local storage setup and mmap availability in the early runtime environment.

## Important APIs/data structures
Uses TLS variables, `mmap`, `MAP_*`/`PROT_*` macros, errno, and integration assertions.

## Control flow
The test verifies TLS data is readable/writable and uses `mmap` to exercise memory mapping dependencies needed by startup/runtime support.

## Dependencies
Depends on libc mmap wrapper, sys_mman headers/macros, errno, and startup TLS initialization.

## Integration points
Validates that Linux startup sets up TLS before user code and that linked syscall wrappers function in startup integration binaries.

## Risks
TLS model, linker layout, and memory mapping flags can vary by architecture.

## Test/build signals
Passing requires correct TLS sentinel behavior and successful mmap-related assertions.
