# Research: sources/linux/tools/testing/selftests/arm64/gcs/gcsstr.S

## Purpose
Minimal assembly test that enables GCS write permission and executes a direct GCS store instruction.

## Important APIs/Data Structures
Defines prctl constants, GCS mode bits, `GCSPR_EL0`, `KSFT_SKIP`, raw syscall print helpers, and `_start`. Emits `.inst 0xd91f1c01` for `GCSSTR x1, x0`.

## Control Flow
`_start` requests `PR_SHADOW_STACK_ENABLE | PR_SHADOW_STACK_WRITE`. On failure it prints a message and exits `KSFT_SKIP`. On success it reads `GCSPR_EL0`, targets the previous slot, executes the GCS store, and exits 0.

## Dependencies
Linked without libc. Requires GCS support and correct raw instruction encoding.

## Integration Points
Built as a standalone kselftest program by the GCS Makefile.

## Risks
No readback validation is performed; instruction completion is the success signal. Writing near the current GCSPR assumes the selected slot is valid for the enabled test mode.

## Test/Build Signals
Exit 0 indicates the write instruction completed. Exit 4 indicates skipped setup.
