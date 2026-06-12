# Research: sources/linux/lib/test-kstrtox.c

## Purpose
`test-kstrtox.c` is a load-time test module for the kernel `kstrto*()` numeric conversion APIs. It verifies successful conversions, invalid inputs, sign handling, base handling, and overflow boundaries across signed and unsigned integer widths.

## Important APIs/Data Structures
- `struct test_fail` stores an input string and base expected to fail.
- `DECLARE_TEST_OK` and `DEFINE_TEST_OK` build typed success tables.
- `TEST_OK()` invokes a conversion function and compares the result.
- `TEST_FAIL()` invokes a conversion function and expects a negative return.
- Test functions cover `kstrtoull`, `kstrtoll`, `kstrtou64`, `kstrtos64`, `kstrtou32`, `kstrtos32`, `kstrtou16`, `kstrtos16`, `kstrtou8`, and `kstrtos8`.

## Control Flow
Each typed test function defines static `__initconst` tables, then runs either `TEST_OK` or `TEST_FAIL`. The module init function calls every typed success and failure test in sequence and returns `-EINVAL`, making the module unload after executing tests rather than remaining loaded.

## Dependencies
The file depends on module/init infrastructure, kernel integer conversion APIs, warning macros, integer typedefs and limits, and format strings matching each tested type.

## Integration Points
This is a test-only module integrated through kernel module loading. It validates conversion helpers used broadly by sysfs, module parameters, boot parameters, and parsers.

## Risks
Tests signal failures with `WARN()` rather than an aggregated return code, and init always returns `-EINVAL`, so automation must inspect logs/warnings. The tables are extensive but still focused on literal strings and do not exercise user-copy wrappers. This source snapshot has a few duplicate test entries, which are harmless for coverage but indicate the file should be reviewed if deduplicated reporting matters.

## Test/Build Signals
The expected runtime signal is no warnings from any test case, followed by module init failure due to the intentional `-EINVAL`. Build signals include correct availability of all `kstrto*()` APIs and format compatibility on the target architecture.
