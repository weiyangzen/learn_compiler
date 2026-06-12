# Research: sources/linux/tools/testing/selftests/x86/corrupt_xstate_header.c

## Purpose
This selftest corrupts reserved XSTATE-header bytes in a signal frame and checks that returning from the signal and scheduling do not crash user space.

## Important APIs/Data Structures
It uses CPUID via `__cpuid_count()` to detect CR4.OSXSAVE, `ucontext_t` to access the signal-frame fpstate, and `helpers.h` to install `SIGUSR1` and `SIGSEGV` handlers.

## Control Flow
`main()` installs handlers, skips when OSXSAVE is disabled, pins itself to CPU 0, raises `SIGUSR1`, corrupts the xstate header in the handler, returns, forks a child to force scheduling, waits, and exits success if no fatal failure occurs.

## Dependencies
It depends on x86 XSAVE support, signal-frame layout assumptions, scheduler behavior, and kselftest CPUID helpers.

## Integration Points
The x86 Makefile builds this as a 64-bit-only target. It uses shared signal helper setup from `helpers.h`.

## Risks
The test currently relies on absence of kernel warnings/crashes as the main signal; it does not verify extended state preservation directly.

## Test/Build Signals
It prints `[SKIP]` when OSXSAVE is disabled, `[RUN]` and `[OK]` milestones otherwise. Kernel logs are important supporting evidence for failures.
