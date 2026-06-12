# Research: sources/linux/tools/testing/selftests/membarrier/Makefile

## Purpose
This Makefile builds the single-threaded and multi-threaded membarrier syscall selftests.

## Important APIs/Data Structures
It sets `CFLAGS += -g $(KHDR_INCLUDES)`, links `LDLIBS += -lpthread`, and declares `TEST_GEN_PROGS := membarrier_test_single_thread membarrier_test_multi_thread`.

## Control Flow
The file includes `../lib.mk`, so kselftest infrastructure compiles both generated programs. Both C files include the shared implementation header rather than linking a separate object.

## Dependencies
Build depends on kernel UAPI headers for `<linux/membarrier.h>`, pthread support, and kselftest headers.

## Integration Points
The Makefile integrates both process shapes into kselftest: one process without extra threads and one with a waiting pthread, validating membarrier semantics in both cases.

## Risks
Because common implementation is header-only, changes to `membarrier_test_impl.h` recompile both tests but can produce duplicate static functions; that is intentional. Missing pthread linkage would break the multi-thread binary.

## Test/Build Signals
Successful build emits two binaries. Runtime skip can occur if `CONFIG_MEMBARRIER` is disabled or required commands are unsupported; otherwise pass/fail is reported through kselftest output.
