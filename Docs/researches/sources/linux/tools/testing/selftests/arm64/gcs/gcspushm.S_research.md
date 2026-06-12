# Research: sources/linux/tools/testing/selftests/arm64/gcs/gcspushm.S

## Purpose
Minimal assembly test that enables GCS push permission and exercises GCSPUSHM/GCSPOPM instructions.

## Important APIs/Data Structures
Defines raw prctl constants, mode bits, `KSFT_SKIP`, simple `putc`/`puts` syscall helpers, and `_start`. Uses raw `sys #3, c7, c7, #0` for GCSPUSHM and `sysl ... #1` for GCSPOPM.

## Control Flow
`_start` calls `PR_SET_SHADOW_STACK_STATUS` with `ENABLE | PUSH`. If enabling fails, it prints a diagnostic and exits `KSFT_SKIP`. Otherwise it pushes and pops a GCS entry and exits 0.

## Dependencies
Linked without libc. Requires GCS hardware/kernel support and assembler acceptance of raw system instruction syntax.

## Integration Points
Built as a direct kselftest program by the GCS Makefile.

## Risks
Failure to enable push mode is treated as skip rather than fail, which assumes missing runtime support. The test does not independently verify the popped value beyond instruction completion.

## Test/Build Signals
Exit 0 means push/pop instructions completed. Exit 4 means skipped due to inability to enable permission.
