# Research: sources/linux/tools/testing/selftests/landlock/scoped_test.c

## Purpose
Checks validation of unknown Landlock scoped access bits when creating a ruleset.

## Important APIs/Data Structures
Uses `landlock_ruleset_attr.scoped`, `LANDLOCK_SCOPE_SIGNAL` as `ACCESS_LAST`, and `landlock_create_ruleset`.

## Control Flow
The single test iterates high bits down to the last known scope bit and asserts `landlock_create_ruleset()` fails with `EINVAL` for unsupported scope masks.

## Dependencies
Depends on Landlock UAPI and the common Landlock kselftest environment.

## Integration Points
Complements behavior tests for signal and abstract UNIX scoping by verifying ABI input validation.

## Risks
Adding new scope constants requires updating `ACCESS_LAST`; otherwise the test could treat a newly valid bit as invalid.

## Test/Build Signals
Success is every unknown scope bit returning `-1` with `errno == EINVAL` and `TEST_HARNESS_MAIN` completing.
