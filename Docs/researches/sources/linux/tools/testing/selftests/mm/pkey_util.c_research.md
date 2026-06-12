# Research: sources/linux/tools/testing/selftests/mm/pkey_util.c

## Purpose
This small utility file implements the syscall wrappers shared by the pkey selftests. It keeps pkey allocation, freeing, and `pkey_mprotect` invocation in one place with consistent debug logging.

## Important APIs/data structures
The exported functions are `sys_pkey_alloc()`, `sys_pkey_free()`, and `sys_mprotect_pkey()`. They call `syscall(SYS_pkey_alloc, ...)`, `syscall(SYS_pkey_free, ...)`, and `syscall(__NR_pkey_mprotect, ...)`, respectively, and use debug macros from `pkey-helpers.h`.

## Control flow
Each wrapper performs one syscall and returns the raw result to the caller. `sys_mprotect_pkey()` clears `errno` before the syscall and emits extra diagnostics when the kernel reports an error.

## Dependencies
It depends on libc `syscall()`, syscall number definitions from system headers or architecture pkey headers, and `pkey-helpers.h` for prototypes and debug macros.

## Integration points
`protection_keys.c` and `pkey_sighandler_tests.c` call these wrappers through declarations in `pkey-helpers.h`. The wrappers form the userspace ABI boundary for tests that allocate keys and attach them to VMAs.

## Risks
The wrappers intentionally do not normalize errno or convert negative syscall returns; callers must check the raw kernel/libc convention carefully. Missing syscall numbers or unsupported kernels will surface as failed or skipped higher-level tests.

## Test/build signals
Build success shows the syscall constants are available. Runtime signal comes indirectly from pkey tests: allocation must return a positive key, free must return zero, and mprotect with valid keys must succeed while invalid cases fail as expected.
