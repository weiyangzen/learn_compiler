# Research: sources/linux/tools/testing/selftests/splice/Makefile

## Purpose
This Makefile builds and registers splice regression tests.

## Important APIs/data structures
- Declares `TEST_PROGS := default_file_splice_read.sh short_splice_read.sh`.
- Declares `TEST_GEN_PROGS_EXTENDED := default_file_splice_read splice_read`.
- Includes `../lib.mk`.

## Control flow
The Makefile delegates compilation and install behavior to the common kselftest rules after identifying the shell tests and helper binaries.

## Dependencies
It depends on the common kselftest make rules and C library/kernel headers exposing `splice`.

## Integration points
The shell tests call the generated helper binaries to exercise default file splice and short splice read behavior.

## Risks
Runtime behavior is kernel and filesystem dependent, but the Makefile does not perform feature detection. Helpers must be available in the same directory as the scripts.

## Test/build signals
Successful build emits `default_file_splice_read` and `splice_read`; runtime signals are the exit codes and diagnostics from both shell scripts.
