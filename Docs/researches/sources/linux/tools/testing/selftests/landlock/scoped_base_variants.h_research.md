# Research: sources/linux/tools/testing/selftests/landlock/scoped_base_variants.h

## Purpose
Defines reusable two-process Landlock domain relationship variants for scoped-access tests.

## Important APIs/Data Structures
Uses kselftest `FIXTURE_VARIANT(scoped_domains)` with booleans `domain_both`, `domain_parent`, and `domain_child`.

## Control Flow
The header adds eight variants: no domain, child-only, parent-only, sibling domains, inherited shared domain, inherited-plus-child, inherited-plus-parent, and inherited-plus-both forked domains. Each variant encodes expected isolation direction for parent-to-child and child-to-parent operations.

## Dependencies
Requires a test file to declare `FIXTURE(scoped_domains)` before including it and to interpret the booleans by enforcing the appropriate domain in parent and/or child.

## Integration Points
Shared by ptrace, signal, and abstract UNIX socket tests to keep their domain matrix consistent.

## Risks
The header is declarative; incorrect interpretation in a including test can invert expected allow/deny behavior. It relies on kselftest macro context being already established.

## Test/Build Signals
Successful compile expands the fixture variants in each including test. Runtime signal is broad coverage over the eight domain combinations without duplicating definitions.
