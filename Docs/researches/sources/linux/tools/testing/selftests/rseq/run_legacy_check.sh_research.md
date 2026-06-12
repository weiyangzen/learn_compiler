# Research: sources/linux/tools/testing/selftests/rseq/run_legacy_check.sh

## Purpose
Runs the `legacy_check` rseq selftest with glibc pthread rseq registration disabled so the binary can validate legacy self-managed registration behavior.

## Important APIs/Data Structures
The script sets `GLIBC_TUNABLES` by appending `glibc.pthread.rseq=0` and then executes `./legacy_check`.

## Control Flow
There is no branching: environment adjustment and direct program execution are the full flow.

## Dependencies
Depends on bash, the current directory containing `legacy_check`, and a glibc that honors the pthread rseq tunable.

## Integration Points
Used by the rseq kselftest make/run layer as a wrapper around the compiled legacy check binary.

## Risks
If the tunable format changes or the binary is missing, the script gives little diagnostic context. Existing `GLIBC_TUNABLES` values are preserved by string append, so malformed inherited values can affect the run.

## Test/Build Signals
A passing signal is the exit status from `legacy_check`. Build systems must generate/install the binary beside the script.
