# Research: sources/linux/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_template.h

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_template.h` provides the macro template that instantiates invalid-PSTATE-mode signal testcases for multiple exception-level mode encodings.

## Important APIs and Data Structures

The main API is `DEFINE_TESTCASE_MANGLE_PSTATE_INVALID_MODE(_mode)`, which emits a `mangle_invalid_pstate_run()` helper and a `struct tdescr tde` with mode-specific `.name` and `.descr` fields.

## Control Flow

Including files call the macro with a mode suffix. The generated run hook validates the incoming context, ORs the invalid mode bits into `uc_mcontext.pstate`, and relies on fake sigreturn validation to raise the expected `SIGSEGV`.

## Dependencies

It depends on `test_signals_utils.h`, `testcases.h`, and arm64 `PSR_MODE_EL*` constants made visible through the harness include graph.

## Integration Points

The one-line `mangle_pstate_invalid_mode_*.c` files include this header and instantiate separate test binaries or objects through the signal Makefile.

## Risks

Macro-generated descriptors hide most behavior from the small `.c` wrappers, so changes to field names, PSTATE constants, or harness expectations affect all mode tests at once.

## Test and Build Signals

Build signals are successful compilation of every mode wrapper; runtime signals are `SIGUSR1` trigger handling followed by the expected `SIGSEGV` after the invalid PSTATE is supplied to sigreturn.
