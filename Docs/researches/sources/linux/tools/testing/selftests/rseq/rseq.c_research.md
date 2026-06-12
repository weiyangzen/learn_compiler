# Research: sources/linux/tools/testing/selftests/rseq/rseq.c

## Purpose
This file implements the local userspace rseq support library used by the selftests. It detects libc-owned rseq registrations, manages self-owned TLS registration, exposes ABI metadata, and provides fallback CPU/node lookup helpers.

## Important APIs/Data Structures
Public globals include `rseq_offset`, `rseq_size`, and `rseq_flags`. The file defines weak references to libc `__rseq_offset`, `__rseq_size`, and `__rseq_flags`, a TLS `union rseq_tls` containing `struct rseq_abi`, and ownership state. Key functions are `rseq_available()`, `__rseq_register_current_thread()`, `rseq_unregister_current_thread()`, `rseq_fallback_current_cpu()`, and `rseq_fallback_current_node()`.

## Control Flow
The constructor `rseq_init()` checks weak libc symbols and, if needed, resolves them with `dlsym(RTLD_NEXT, ...)`. If libc already owns rseq, it copies offset, size, and flags and applies special handling for legacy 20/32 byte sizes. Otherwise it marks self-ownership and computes the TLS offset from `rseq_thread_pointer()`. Registration chooses a kernel feature size from `AT_RSEQ_FEATURE_SIZE`, uses legacy allocation when requested or required, calls the `rseq` syscall, and updates `rseq_size` after the first success. The destructor clears self-owned metadata.

## Dependencies
The implementation depends on `syscall(__NR_rseq)`, `getauxval(AT_RSEQ_FEATURE_SIZE/AT_RSEQ_ALIGN)`, `dlsym`, scheduler and getcpu syscalls, `rseq.h`, `rseq-abi.h`, and architecture thread-pointer helpers.

## Integration Points
All rseq test binaries link against `librseq.so` built from this file. The architecture headers depend on `rseq_offset` and ABI accessors exposed through `rseq.h`. `check_optimized.c`, `legacy_check.c`, `basic_test.c`, and `param_test.c` exercise different registration modes.

## Risks
Ownership detection must coexist with multiple libc versions and static/dynamic linking. Feature-size handling is subtle because older glibc values can report 20 or 32 bytes while allocation differs. Once one thread registers successfully, later thread registration failure is treated as incoherent and aborts.

## Test/Build Signals
Build requires `-ldl` and Linux auxv/rseq syscall definitions. Runtime success is observed through zero registration return values, valid CPU fields after registration, and clean unregister behavior across multithreaded tests.
