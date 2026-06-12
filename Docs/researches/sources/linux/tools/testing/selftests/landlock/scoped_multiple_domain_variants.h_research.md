# Research: sources/linux/tools/testing/selftests/landlock/scoped_multiple_domain_variants.h

## Purpose
Defines reusable three-process domain variants for tests comparing scoped domains with unscoped or unrelated Landlock domains.

## Important APIs/Data Structures
Introduces `enum sandbox_type` with `NO_SANDBOX`, `SCOPE_SANDBOX`, and `OTHER_SANDBOX`, plus `FIXTURE_VARIANT(scoped_vs_unscoped)` fields for all, parent, children, child, and grandchild domains.

## Control Flow
Seven variants encode combinations where a grandchild interacts with parent and child sockets or signal targets. The comments document the expected allow/deny paths for each topology.

## Dependencies
Requires kselftest fixture macro context and including tests that know how to create scoped versus other Landlock domains.

## Integration Points
Used by the abstract UNIX scoped test to drive parent/child/grandchild policy matrices.

## Risks
The enum values are local to the header and must not collide with similarly named enums in includers. Expected behavior depends on the including test mapping `OTHER_SANDBOX` to a non-scope Landlock domain.

## Test/Build Signals
Build success confirms macro expansion in a prepared fixture. Runtime signal is coverage over multi-domain inheritance and isolation cases.
