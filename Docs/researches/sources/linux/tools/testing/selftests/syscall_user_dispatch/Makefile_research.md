# Research: sources/linux/tools/testing/selftests/syscall_user_dispatch/Makefile

## Purpose
This Makefile defines the syscall user dispatch selftest build targets for kselftest. It compiles both the correctness test and benchmark, and adds architecture-specific assembler support on x86_64.

## Important APIs/Data Structures
`TEST_GEN_PROGS := sud_test` declares the generated selftest binary. `TEST_GEN_PROGS_EXTENDED := sud_benchmark` marks the benchmark as an extended generated program. `CFLAGS` adds `-Wall`, static linking, and `-luring`. `top_srcdir` defaults to `../../../../..`, and `include ../lib.mk` integrates with kselftest rules. The conditional `ifeq ($(ARCH),x86_64)` appends `sud_benchmark_aux.o` to the benchmark.

## Control Flow
Make evaluates the architecture conditional, extends object dependencies for x86_64, and delegates standard targets to `lib.mk`.

## Dependencies
The build depends on the kselftest `lib.mk`, a static-capable toolchain, liburing availability due to `-luring`, and `sud_benchmark_aux.o` for x86_64 benchmark support.

## Integration Points
The Makefile is consumed by the broader `tools/testing/selftests` build. `sud_test` is the normal test program; `sud_benchmark` is built for manual or extended performance measurement.

## Risks
Static linking with `-luring` can fail on systems without static liburing even though the listed C files do not visibly use io_uring APIs. The x86_64 auxiliary object must match the benchmark's `syscall_dispatcher_start/end` symbols.

## Test/Build Signals
Successful `make` produces `sud_test` and `sud_benchmark`. Runtime test pass depends on a kernel with `CONFIG_SYSCALL_USER_DISPATCH` and the prctl ABI.
