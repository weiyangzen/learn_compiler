# Research: sources/linux/lib/tests/glob_kunit.c

## Purpose
This KUnit suite validates `glob_match()` behavior for literals, empty strings, character classes, negated classes, ranges, `?`, `*`, and backtracking-heavy wildcard patterns.

## Important APIs/data structures
The target API is `glob_match()` from `<linux/glob.h>`. Test inputs are stored in `struct glob_test_case` with `pat`, `str`, and `expected` fields. `glob_case_to_desc()` provides parameter descriptions for KUnit output.

## Control flow
`KUNIT_ARRAY_PARAM(glob, glob_test_cases, glob_case_to_desc)` generates one parameter per fixture. `glob_test_match()` reads `test->param_value`, calls `glob_match()`, and compares the result with the expected boolean. Fixtures progress from simple literals to character class edge cases and multi-asterisk backtracking scenarios.

## Dependencies
The file includes `<kunit/test.h>`, `<linux/glob.h>`, and `<linux/module.h>`. It depends on KUnit parameterized test support.

## Integration points
The suite name is `"glob"` and registration uses `kunit_test_suite(glob_test_suite)`. The Makefile builds it through `obj-$(CONFIG_GLOB_KUNIT_TEST) += glob_kunit.o`.

## Risks
The fixtures encode detailed parsing semantics for unusual bracket expressions, so changes to glob syntax interpretation may require careful review. The suite is fixture-driven and does not fuzz arbitrary patterns, so catastrophic backtracking or long-string behavior is not broadly covered.

## Test/build signals
Passing means each fixture's `glob_match()` result equals its expected boolean. Build success requires `CONFIG_GLOB_KUNIT_TEST`.
