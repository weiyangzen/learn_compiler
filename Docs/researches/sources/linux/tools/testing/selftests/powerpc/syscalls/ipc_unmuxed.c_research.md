# Research: sources/linux/tools/testing/selftests/powerpc/syscalls/ipc_unmuxed.c

## Purpose
Checks that PowerPC exposes individual unmuxed System V IPC syscall entry points rather than only the legacy ipc multiplexer. This file has 57 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `ipc_unmuxed`, `main`. Key macros/constants: `_GNU_SOURCE`, `DO_TEST`, `DO_TEST`.

## Control Flow
`main()` registers the named case with `test_harness`.

## Dependencies
Explicit includes/imports: `errno.h`, `stdio.h`, `unistd.h`, `sys/syscall.h`, `utils.h`, `ipc.h`, `ipc.h`. Additional dependencies: PowerPC syscall numbers and kernel interfaces exposed through headers or procfs.

## Integration Points
Integrates with the syscall kselftest group and kernel ABI entry points, using direct syscall invocation to avoid libc wrappers hiding architecture behavior.

## Risks
main risk is architecture drift: constants, syscall numbers, or helper prototypes must remain aligned with kernel headers and the local harness.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration.
