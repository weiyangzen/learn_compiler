# Research: sources/linux/drivers/hid/hid-uclogic-params-test.c

## Purpose
KUnit tests for UC-Logic parameter parsing and event-hook cleanup idempotence.

## Important APIs/Data Structures
- `struct uclogic_parse_ugee_v2_desc_case`: parameterized UGEE v2 string-descriptor parse case.
- `uclogic_parse_ugee_v2_desc_cases[]`: covers invalid descriptor, zero resolution, buttons, dial, and mouse frame types.
- `hid_test_uclogic_parse_ugee_v2_desc()`: verifies parsed descriptor parameters and frame type.
- `hid_test_uclogic_params_cleanup_event_hooks()`: verifies repeated cleanup after event hook initialization.

## Control Flow
The parse test runs through KUnit array parameters, calls `uclogic_params_parse_ugee_v2_desc()`, checks the return value, and on success compares each expected physical/logical maximum and frame button count. The cleanup test builds fake HID/device data, initializes UGEE v2 event hooks, and calls `uclogic_params_cleanup_event_hooks()` repeatedly, expecting the pointer to be cleared each time.

## Dependencies
- KUnit framework.
- UC-Logic params and rdesc headers.
- Inclusion into `hid-uclogic-params.c` under `CONFIG_HID_KUNIT_TEST` so static helpers are visible.

## Integration Points
- Registered as `hid_uclogic_params_test`.
- Protects parsing used by UGEE v2 device initialization and cleanup used by core remove/error paths.

## Risks
- Tests use synthetic descriptors and fake HID data, so they do not validate USB descriptor retrieval or interface probing.
- Cleanup coverage focuses on event hooks, not all parameter descriptor ownership paths.
- Frame type coverage is tied to current enum values in the params header.

## Test/Build Signals
- Enabled through `CONFIG_HID_KUNIT_TEST`.
- Passing KUnit results indicate UGEE v2 string parsing and event hook cleanup remain stable.
