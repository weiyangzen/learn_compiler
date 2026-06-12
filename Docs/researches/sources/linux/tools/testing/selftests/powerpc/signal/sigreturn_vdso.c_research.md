# Research: sources/linux/tools/testing/selftests/powerpc/signal/sigreturn_vdso.c

## Purpose
Verifies that signal return uses a VDSO trampoline address discoverable from process mappings. This file has 127 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `search_proc_maps`, `sigusr1_handler`, `test_sigreturn_vdso`, `main`. Data structures: `sigaction`. Key macros/constants: `_GNU_SOURCE`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `errno.h`, `stdio.h`, `signal.h`, `stdlib.h`, `string.h`, `sys/mman.h`, `sys/types.h`, `unistd.h`, `assert.h`, `utils.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case.
