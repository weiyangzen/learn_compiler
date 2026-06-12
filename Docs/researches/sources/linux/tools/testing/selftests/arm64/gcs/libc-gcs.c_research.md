# Research: sources/linux/tools/testing/selftests/arm64/gcs/libc-gcs.c

## Purpose
Libc-linked GCS test harness. It validates function calls, pthread inheritance, GCS terminator discovery, ptrace/process_vm access, map_shadow_stack variants, stack switching, overflow faults, invalid mapping sizes, and invalid `mprotect()` changes.

## Important APIs/Data Structures
Uses `kselftest_harness` tests and fixtures. `gcs_recurse()` creates call depth. `my_syscall2()` performs raw prctl syscalls with zeroed unused args. Fixtures `map_gcs`, `map_invalid_gcs`, and `invalid_mprotect` parameterize stack sizes, cap/marker flags, invalid sizes, and protection flags. It uses `struct user_gcs`, `NT_ARM_GCS`, `PTRACE_GETREGSET`, `PTRACE_PEEKDATA`, `PTRACE_POKEDATA`, `process_vm_readv`, `gcsss1()`, and `gcsss2()`.

## Control Flow
`main()` skips without GCS, force-enables GCS using raw syscall if needed, then exits through `test_harness_run()` to avoid returning through a libc unaware of GCS. Tests run in harness children. They verify call/return, new pthread state, GCS memory contents, ptrace access to child GCS, valid mapped stack layouts, pivoting to mapped stacks, expected SIGSEGV on write/overflow, rejection of invalid sizes, and rejection of executable mprotect.

## Dependencies
Depends on libc, pthreads, GCS HWCAP, GCS UAPI, ptrace/process_vm syscalls, and `gcs-util.h`.

## Integration Points
Exercises GCS in a normal libc-linked process, complementing `basic-gcs.c` nolibc coverage and assembly-only instruction tests.

## Risks
Some libcs may not understand GCS, which is why the program avoids returning after enabling. Pointer arithmetic in fixture logging adds element counts, not bytes, so diagnostics may be imprecise. Ptrace tests are complex because the harness already forks each test.

## Test/Build Signals
Harness output reports each `TEST`, fixture variant, and signal-expected case. Build needs pthread linkage from the Makefile.
