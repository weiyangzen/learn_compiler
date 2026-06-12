# Research: sources/linux/lib/tests/string_helpers_kunit.c

## Purpose
This file tests string helper APIs for escaping, unescaping, human-readable size formatting, and ASCII upper/lower conversion.

## Important APIs/Data Structures
- `struct test_string`, `struct test_string_1`, and `struct test_string_2` define input/output fixtures for unescape and escape combinations.
- `escape0` tests escaping without a dictionary; `escape1` tests escaping with `TEST_STRING_2_DICT_1`.
- `strings_upper` and `strings_lower` cover case conversion.
- Helper functions compare returned lengths and bytes, locate expected escape outputs by flags, and strip unit substrings for size-format option testing.

## Control Flow
`test_get_size()` runs `string_get_size()` across decimal and binary units plus options that remove spaces or byte suffixes. `test_upper_lower()` allocates destination buffers and validates `string_upper()` and `string_lower()`. `test_unescape()` iterates all unescape flag combinations, one random inplace unescape case, and all escape flag combinations with and without dictionaries, also checking length return behavior for zero-size output.

## Dependencies
The file depends on KUnit, array sizing, kernel/string helpers, random selection for the inplace unescape flag, allocation helpers, and `<linux/string_helpers.h>` flag definitions.

## Integration Points
The suite registers as `string_helpers`. It protects `string_unescape*()`, `string_escape_mem()`, `string_get_size()`, `string_upper()`, and `string_lower()` behavior used by diagnostics, sysfs/proc output, and string sanitization.

## Risks
The escape matrix is large and exact-output sensitive; intentional changes in escape priority, dictionary semantics, or non-printable handling will require fixture updates. The inplace unescape coverage uses a random flag combination, so that specific subcase varies per run.

## Test/Build Signals
Passing confirms exact output buffers and return lengths for all enumerated flag combinations, expected size strings for representative values up to `U64_MAX`, and correct case conversion.
