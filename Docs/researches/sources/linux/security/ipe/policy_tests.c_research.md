# Research: sources/linux/security/ipe/policy_tests.c
## Purpose
This file defines KUnit tests for unsigned IPE policy parsing and malformed wide-string input.

## Important APIs/Data Structures
- `struct policy_case` pairs policy text, expected errno, and a test description.
- `policy_cases[]` covers valid and invalid syntax scenarios.
- `ipe_parser_unsigned_test()` verifies parser outcomes through `ipe_new_policy()`.
- `ipe_parser_widestring_test()` verifies wide-character policy input is rejected.
- `kunit_test_suite()` registers the `ipe-parser` suite.

## Control Flow
KUnit parameterization runs the unsigned parser test for each policy case. Expected failures compare `PTR_ERR(pol)` to the case errno. Expected successes assert parsed policy presence, text preservation, and unsigned PKCS#7 fields.

## Dependencies
The file depends on KUnit, IPE policy lifecycle APIs, and the parser behavior in `policy_parser.c`.

## Integration Points
The IPE Makefile includes this object under `CONFIG_SECURITY_IPE_KUNIT_TEST`. These tests are a build/runtime signal for parser changes.

## Risks
The tests focus on parsing outcomes rather than semantic evaluation. Configuration-dependent properties can be parsed even if their evaluators are disabled, so evaluator tests are still needed. Embedded NUL cases depend on C string length behavior used in the test itself.

## Test/Build Signals
Expected TAP output from KUnit should show the `ipe-parser` suite passing. Parser regressions should surface as errno mismatches or unexpected successful/failed policy creation.
