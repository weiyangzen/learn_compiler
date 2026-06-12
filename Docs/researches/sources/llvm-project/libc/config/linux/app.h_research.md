# Research: sources/llvm-project/libc/config/linux/app.h

## Purpose
Defines Linux application property structures used by LLVM libc startup and TLS setup code.

## Important APIs/data structures
`TLSImage` records TLS address, total size, initialized size, and alignment. `Args` stores `argc` and a fake flexible `argv` array. `AppProperties` stores page size, argument block, TLS image, and environment pointer. `TLSDescriptor` records allocated TLS size, address, and thread pointer value.

## Control flow
The header declares weak global `app` and functions `init_tls`, `cleanup_tls`, and `set_thread_ptr`; implementation control flow lives elsewhere.

## Dependencies
Depends on `hdr/stdint_proxy.h`, LLVM libc config macros, and architecture property macros. TLS operations depend on architecture ABI conventions for thread pointer layout.

## Integration points
Used by Linux startup code, environment setup, TLS initialization, and low-level thread support.

## Risks
Incorrect TLS size, alignment, or thread pointer semantics can corrupt thread-local storage. The fake flexible array in `Args` relies on external memory layout guarantees.

## Test/build signals
Startup tests, TLS tests, environment/argv tests, and architecture-specific thread pointer tests are the meaningful signals.
