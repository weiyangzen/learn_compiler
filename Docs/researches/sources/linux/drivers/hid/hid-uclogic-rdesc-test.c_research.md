# Research: sources/linux/drivers/hid/hid-uclogic-rdesc-test.c

## Purpose
KUnit tests for UC-Logic report-descriptor template placeholder substitution.

## Important APIs/Data Structures
- `struct uclogic_template_case`: template, parameter list, and expected output.
- Parameter arrays for full/sparse pen placeholders and frame button usage maximum.
- Template fixtures for empty, undersized, no-placeholder, dangling-placeholder, full placeholder, and missing-parameter cases.
- `hid_test_uclogic_template()`: applies `uclogic_rdesc_template_apply()` and checks byte equality.

## Control Flow
KUnit parameterization runs each template case through `uclogic_rdesc_template_apply()`. The result must be non-null and match the expected buffer over the original template size, then is freed with `kfree()`.

## Dependencies
- KUnit framework.
- `hid-uclogic-rdesc.h` placeholder macros, placeholder enum, and template API.
- `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` for the exported template helper.

## Integration Points
- Registered as `hid_uclogic_rdesc_test`.
- Protects the descriptor templating utility used by UC-Logic parameter initialization for pen and frame descriptors.

## Risks
- Tests validate byte substitution but not semantic HID descriptor correctness.
- Expected comparisons use template size, matching the helper's in-place replacement design; they do not test variable-length expansion.
- Coverage is focused on placeholder scanning edge cases, not every exported descriptor array.

## Test/Build Signals
- Enabled through KUnit build configuration.
- Passing results indicate placeholder replacement remains stable for pen 32-bit values and frame usage maximum replacements.
