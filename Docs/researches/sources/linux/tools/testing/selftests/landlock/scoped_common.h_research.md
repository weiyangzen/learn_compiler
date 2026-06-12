# Research: sources/linux/tools/testing/selftests/landlock/scoped_common.h

## Purpose
Provides a small helper to create and enforce a Landlock scoped domain for a caller-supplied scope mask.

## Important APIs/Data Structures
Defines `create_scoped_domain(struct __test_metadata *, __u16 scope)` around `landlock_ruleset_attr.scoped`, `landlock_create_ruleset`, `enforce_ruleset`, and `close`.

## Control Flow
The helper creates a ruleset with only the requested scoped access field, asserts creation succeeded, enforces it through common test infrastructure, and closes the ruleset fd.

## Dependencies
Depends on Landlock UAPI definitions, kselftest assertion macros, and `enforce_ruleset()` from the common Landlock test helpers.

## Integration Points
Included by scoped signal and abstract UNIX socket tests to avoid repeating ruleset creation.

## Risks
It assumes the caller has already handled required privilege/no-new-privs setup through `enforce_ruleset()` or surrounding helpers. Scope width is `__u16`, so future scope bits beyond that would need review.

## Test/Build Signals
Compile success requires the including file to have included the common Landlock test environment. Runtime success is no assertion failure during scoped ruleset creation/enforcement.
