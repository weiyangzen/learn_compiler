# Research: sources/linux/drivers/hid/hid-uclogic-core-test.c

## Purpose
KUnit coverage for the UC-Logic core raw-event hook matcher, verifying that exact raw events schedule hook work and near misses do not match.

## Important APIs/Data Structures
- `struct uclogic_raw_event_hook_test`: test vector containing an event buffer, size, and expected match result.
- `hook_events[]`: events installed into the hook list.
- `test_events[]`: exact matches and mismatched length/order/content cases.
- `hid_test_uclogic_exec_event_hook_test()`: constructs a fake `uclogic_params.event_hooks` list and calls `uclogic_exec_event_hook()`.

## Control Flow
The test allocates the event hook list with KUnit-managed memory, appends two hooks with copied event payloads and a no-op work handler, then iterates test vectors. Each event is passed to `uclogic_exec_event_hook()`, and the returned boolean is asserted against the expected exact-match behavior.

## Dependencies
- KUnit test framework.
- `hid-uclogic-params.h` for `struct uclogic_params` and hook structures.
- Inclusion into `hid-uclogic-core.c` under `CONFIG_HID_KUNIT_TEST`, giving access to the static function under test.

## Integration Points
- Registered as the `hid_uclogic_core_test` KUnit suite.
- Exercises core matching logic used by UGEE wireless reconnect event hooks configured by the params layer.

## Risks
- The fake work function means the test verifies scheduling decision, not asynchronous work execution effects.
- It does not cover an empty hook list, null `event_hooks`, or concurrent cleanup.
- Because it is included into the C file for static access, symbol visibility differs from a normal separately compiled unit test.

## Test/Build Signals
- Enabled through `CONFIG_HID_KUNIT_TEST`.
- Passing KUnit result confirms exact size and byte-for-byte matching semantics for event hooks.
