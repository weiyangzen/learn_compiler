# Research: sources/linux/tools/testing/selftests/capabilities/validate_cap.c

## Purpose
This helper executable verifies the capability state observed after `execve`. It is launched by `test_execve.c` with expected booleans for effective, permitted, inheritable, and ambient capability membership.

## Important APIs/data structures
- `bool_arg` parses boolean command-line arguments.
- `main` reads expected values, queries process capability sets with libcap-ng and/or prctl interfaces, compares actual state, and exits success or failure.
- Focuses on a specific capability chosen by the parent test's scenario.

## Control flow
The parent passes expected capability-set membership as arguments. The helper parses them, inspects its current process capability sets immediately after exec, prints mismatches, and returns a nonzero status when actual state differs from expected state.

## Dependencies
The helper depends on libcap-ng, Linux capability/prctl APIs, and being invoked in the controlled environment established by `test_execve.c`.

## Integration points
It is not a standalone broad test; it is the assertion endpoint for the capabilities exec selftest. Its exit status is consumed by the parent process through fork/wait.

## Risks
- Argument order must remain synchronized with `test_execve.c`.
- Any library or runtime behavior that changes capabilities before `main` could affect observations.
- A helper bug can make many parent scenarios appear to fail or pass incorrectly.

## Test/build signals
Build signal is successful creation of the `validate_cap` helper. Runtime signal is exit status zero when invoked with expectations matching the current capability state and nonzero on deliberate mismatches.
