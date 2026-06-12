# Research: sources/linux/tools/testing/selftests/signal/Makefile

## Purpose
This Makefile builds the generic signal selftests in this directory.

## Important APIs/data structures
- Sets `CFLAGS = -Wall`.
- Declares `TEST_GEN_PROGS = mangle_uc_sigmask` and appends `sas`.
- Includes `../lib.mk` for common kselftest build and install rules.

## Control flow
The Makefile only declares generated test binaries and delegates compilation rules to `lib.mk`.

## Dependencies
It depends on the kselftest make infrastructure and host support for standard signal, ucontext, and sigaltstack APIs used by the listed C tests.

## Integration points
It integrates the two generic signal tests into the selftest build and run flow.

## Risks
The Makefile has no feature detection for kernel support such as `SS_AUTODISARM`; unsupported behavior is handled at runtime by the tests.

## Test/build signals
Successful build emits `mangle_uc_sigmask` and `sas`. Runtime signals are TAP/kselftest output from each binary.
