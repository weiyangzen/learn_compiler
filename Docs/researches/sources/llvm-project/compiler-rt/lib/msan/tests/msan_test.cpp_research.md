# Research: sources/llvm-project/compiler-rt/lib/msan/tests/msan_test.cpp

## Purpose
This large file is the main MemorySanitizer unit and integration test suite. It verifies shadow propagation, origin tracking, runtime allocator behavior, libc/POSIX interceptor annotations, thread handling, vector/intrinsic handling, and selected platform-specific interceptors.

## Important APIs/Data Structures
Important helper APIs include `EXPECT_POISONED`, `EXPECT_NOT_POISONED`, `EXPECT_UMR`, `EXPECT_UMR_O`, `TrackingOrigins`, `GetPoisoned`, `GetPoisonedO`, `Poisoned`, and `TestForNotPoisoned`. The tests directly exercise public sanitizer interfaces such as `__msan_poison`, `__msan_partial_poison`, `__msan_test_shadow`, `__msan_set_origin`, `__msan_get_origin`, `__msan_get_umr_origin`, `__msan_set_expect_umr`, `__msan_print_shadow`, and allocator interface calls like `__sanitizer_get_allocated_size`.

The file defines small test-only structures including socket address wrappers, by-value aggregate structures, structs with padding, temporary fstab helper state, signal/condition helper arguments, and vector intrinsic helpers.

## Control Flow
The test flow is GoogleTest-driven. Early tests establish core MSan invariants: malloc returns poisoned memory, initialized assignments clear poison, arithmetic and casts propagate shadow, control-flow uses trigger expected uninitialized-memory reports, and stack/argument/return propagation works. The middle of the file exercises interceptors for filesystem, sockets, DNS, process info, strings, wide strings, locale conversion, math functions with output parameters, time APIs, dynamic loading, memory mapping, signals, pthread APIs, password/group databases, word expansion, and allocation APIs. Later tests cover varargs, by-value structs, vector intrinsics, unaligned loads/stores, origin propagation, allocator ownership queries, BMI intrinsics, exception personality suppression, timers, and service database lookups.

Most positive tests poison buffers or scalars first, call a libc/runtime operation, and assert that only the bytes written by the operation become unpoisoned. Negative tests intentionally use poisoned inputs inside `EXPECT_UMR` to verify diagnostic paths.

## Dependencies
The file depends on GoogleTest through `msan_test_config.h`, `sanitizer_common/tests/sanitizer_test_utils.h`, `sanitizer/allocator_interface.h`, and `sanitizer/msan_interface.h`. It also depends heavily on system headers and libc/POSIX facilities: sockets, netdb, dlfcn, pthreads, shared memory, sysctl or sysinfo, stat/statfs/statvfs, mman, wordexp, locale/string/wide-string conversion, math, and platform-specific CPU/vector headers.

## Integration Points
The suite is an executable consumer of MSan compiler instrumentation and runtime interceptors. It integrates with the sanitizer allocator interface, dynamic loader support for `libmsan_loadable.<arch>.so`, platform macro gates for Linux, FreeBSD, NetBSD, glibc, musl, AVX2, SSE2, and x86 BMI, and GoogleTest skip/disable conventions.

## Risks
The file is platform-sensitive: tests depend on `/proc`, `/etc/passwd`, `/etc/group`, `/etc/services`, dynamic shared-object names, CPU feature availability, libc-specific APIs, and exact interceptor semantics. Some tests intentionally use disabled or conditional cases because behavior differs across OS/libc variants. False positives can arise when an interceptor over-poisons or under-unpoisons structure padding, output buffers, terminators, or errno-style failure paths. Origin tests are also gated because they require origin tracking support.

## Test/Build Signals
The build signal is successful compilation with MSan instrumentation and the sanitizer test utilities. Runtime signal is the GoogleTest result. Strong signals include passing `MemorySanitizerSanity.PoisonInMalloc`, interceptor tests that verify output buffers become unpoisoned, origin tests under origin-tracking mode, and allocator interface tests for ownership and allocated size. Conditional failures usually point to platform interceptor drift or environment assumptions rather than ordinary unit logic.
