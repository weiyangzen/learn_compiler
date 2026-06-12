# Research: sources/llvm-project/libc/test/integration/startup/linux/CMakeLists.txt

## Purpose
Registers Linux startup integration tests when the target architecture has startup support.

## Important APIs/data structures
Uses an architecture existence guard, `add_custom_target`, and `add_integration_test` for argv/env, missing-argument signatures, TLS, init/fini arrays, and IFUNC/IRELATIVE tests.

## Control flow
The file returns early if `startup/linux/${LIBC_TARGET_ARCHITECTURE}` is absent; otherwise it creates `libc-startup-tests` and registers seven startup tests.

## Dependencies
Only the TLS test lists explicit libc dependencies for mmap and errno support; other tests rely on startup/link behavior and integration assertions.

## Integration points
Connects Linux-specific startup entry code to integration binaries that exercise process entry contracts.

## Risks
Architecture support controls whether tests exist; failures can arise from linker relocation handling rather than C++ test logic.

## Test/build signals
Configuration should either skip with a message for unsupported architecture or create named startup integration tests.
