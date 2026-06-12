# Research: sources/linux/tools/testing/selftests/powerpc/signal/signal_tm.c

## Purpose
Stress-tests signal delivery while transactional memory state is active or suspended. This file has 107 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `signal_handler`, `test_signal_tm`, `main`. Data structures: `sigaction`. Key macros/constants: `MAX_ATTEMPT`, `TIMEOUT`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `errno.h`, `stdlib.h`, `stdio.h`, `string.h`, `signal.h`, `unistd.h`, `altivec.h`, `utils.h`, `../tm/tm.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
