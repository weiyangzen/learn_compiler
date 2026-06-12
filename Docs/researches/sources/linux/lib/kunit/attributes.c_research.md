# Research: sources/linux/lib/kunit/attributes.c

## Purpose
This file implements KUnit test attributes, attribute printing, and attribute-based filtering. Attributes currently include speed, module name, and whether a suite is an init suite.

## Important APIs and Data Structures
- `struct kunit_attr` describes an attribute's name, getter, string conversion, filter function, default value, and print policy.
- `kunit_attr_list` defines `speed`, `module`, and `is_init`.
- `kunit_print_attr()` emits attribute metadata into KUnit logs.
- `kunit_get_filter_count()` counts comma-separated filters.
- `kunit_next_attr_filter()` parses one filter expression.
- `kunit_filter_attr_tests()` copies a suite with only tests that pass a filter, or marks filtered tests skipped when action is `"skip"`.

## Control Flow
Printing iterates the attribute list, skips attributes based on print policy and test/suite context, converts values to strings, and logs them with indentation. Filtering parses operators from strings, resolves attribute names, evaluates default, suite, and test attribute values, and chooses the most specific set value for each test. Matching tests are copied into a new suite; nonmatching tests can be retained as skipped when requested.

## Dependencies
The file depends on `<kunit/test.h>` and `<kunit/attributes.h>`, plus KUnit suite/test iteration macros, logging, allocation, and string helpers.

## Integration Points
`executor.c` uses this file to parse `kunit.filter` module parameters, filter suite sets before execution, and list attributes when `action=list_attr`. Test suites set attributes in `struct kunit_case` and `struct kunit_suite`.

## Risks
Filter parsing mutates the input string by inserting null terminators at comma boundaries. String filters reject ordering operators, and enum/bool filters require exact symbolic values. Empty filtered suites are returned as `NULL`, so callers must distinguish no-match from allocation or parse errors. The `skip` action mutates copied test case status values.

## Test/Build Signals
`executor_test.c` covers filter counting, parsing, attribute filtering to non-empty and empty sets, and skip action behavior. Runtime listing with `kunit.action=list_attr` also exercises attribute printing.
