# Research: sources/linux/tools/testing/selftests/powerpc/signal/sigreturn_unaligned.c

## Purpose
Checks kernel handling of an intentionally unaligned signal context during sigreturn. This file has 43 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `sigusr1_handler`, `test_sigreturn_unaligned`, `main`. Data structures: `sigaction`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `signal.h`, `stdio.h`, `stdlib.h`, `string.h`, `ucontext.h`, `unistd.h`, `utils.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case.
