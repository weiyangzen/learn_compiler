# Research: sources/linux/tools/testing/selftests/powerpc/syscalls/rtas_filter.c

## Purpose
Exercises RTAS syscall filtering by issuing firmware calls with controlled argument buffers and kernel-region addresses. This file has 224 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `get_property`, `rtas_token`, `read_kregion_bounds`, `rtas_call`, `test`, `main`. Data structures: `rtas_args`, `region`, `region`, `rtas_args`, `region`. Key macros/constants: `cpu_to_be32`, `be32_to_cpu`, `cpu_to_be32`, `be32_to_cpu`, `RTAS_IO_ASSERT`, `RTAS_UNKNOWN_OP`, `BLOCK_SIZE`, `PAGE_SIZE`, `MAX_PAGES`.

## Control Flow
`main()` registers the named case with `test_harness`.

## Dependencies
Explicit includes/imports: `byteswap.h`, `stdint.h`, `inttypes.h`, `linux/limits.h`, `stdio.h`, `string.h`, `sys/syscall.h`, `sys/types.h`, `unistd.h`, `stdarg.h`, `stdlib.h`, `fcntl.h`. Additional dependencies: PowerPC syscall numbers and kernel interfaces exposed through headers or procfs.

## Integration Points
Integrates with the syscall kselftest group and kernel ABI entry points, using direct syscall invocation to avoid libc wrappers hiding architecture behavior.

## Risks
RTAS availability is platform-specific and bad address filtering must not rely on firmware side effects.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration.
