# Research: sources/linux/tools/testing/selftests/x86/sigaltstack.c

## Purpose
Tests alternate signal stack sizing and enforcement, especially the kernel-required minimum signal stack size exposed through auxv.

## Important APIs/Data Structures
Uses `setup_altstack()`, handlers `sigsegv()` and `sigalrm()`, `test_sigaltstack()`, constants `ENFORCED_MINSIGSTKSZ` and `AT_MINSIGSTKSZ`, and `sigaltstack()`/`getauxval()` style ABI behavior.

## Control Flow
`main()` computes the enforced minimum, installs handlers, and calls `test_sigaltstack()` for candidate stack sizes. The test maps memory, registers it as an alternate stack, triggers signal delivery, and checks whether the kernel accepts or rejects each size as expected.

## Dependencies
Uses POSIX signals, alternate signal stacks, `mmap`, errno, aux vector minimum stack metadata, and x86 signal frame sizing.

## Integration Points
Exercises kernel signal stack validation and the user-visible `AT_MINSIGSTKSZ` contract consumed by runtimes.

## Risks
Signal frame sizes can vary with CPU features; hard-coded thresholds must track kernel ABI, and handler recursion or mapping failures can produce misleading failures.

## Test/Build Signals
Passing output means too-small alternate stacks fail and acceptable stacks deliver handlers correctly; build requires GNU signal and auxv definitions.
