# Research: sources/linux/drivers/platform/chrome/cros_ec_proto_test.c

## Purpose

This file is the KUnit test suite for the shared ChromeOS EC protocol helpers in `cros_ec_proto.c`. It constructs a fake EC device and scripted transfer responses to validate protocol formatting, negotiation, error propagation, event handling, feature discovery, sensor-count logic, and the generic command helper.

## Important APIs/Data Structures

- `struct cros_ec_proto_test_priv` stores the test `struct cros_ec_device`, associated `struct cros_ec_dev`, backing device, and fixed input/output buffers.
- Test cases call public APIs such as `cros_ec_prepare_tx()`, `cros_ec_check_result()`, `cros_ec_query_all()`, `cros_ec_cmd_xfer()`, `cros_ec_cmd_xfer_status()`, `cros_ec_get_next_event()`, `cros_ec_get_host_event()`, `cros_ec_check_features()`, `cros_ec_get_sensor_count()`, and `cros_ec_cmd()`.
- The suite depends on `cros_ec_proto_test_util.[ch]` to enqueue expected mock transfers and inspect consumed commands.
- `cros_ec_proto_test_cases[]` is the KUnit case table and `cros_ec_proto_test_suite` wires per-test init and exit.

## Control Flow

- `cros_ec_proto_test_init()` allocates and initializes fake EC state, mutexes, class/platform data, buffers, default protocol fields, and mock callback pointers.
- Each test scripts EC replies with helper mocks, calls one public protocol API, and asserts command fields, return values, copied data, event state, or callback selection.
- Query tests cover normal protocol v3 probing, missing PD passthrough, proto2 fallback, transfer failures, short replies, missing MKBP, host sleep probing, and wake-mask defaults.
- Transfer tests verify clamping of receive size, direct and passthrough output-size checks, protocol v2/v3 callback selection, missing callback behavior, and `EC_RES_IN_PROGRESS` polling paths.
- Event tests validate legacy keyboard-state fallback, suspended EC behavior, MKBP response versions, host-event wake suppression for RTC or masked events, and host-event extraction.
- Feature and sensor tests validate cached feature flags, failed feature fetch cleanup, motion-sense sensor count, and legacy LPC memory-map fallback.

## Dependencies

- KUnit core from `<kunit/test.h>`.
- EC command structures and constants from Chrome EC platform headers.
- Local mocked transport utilities in `cros_ec_proto_test_util.c`.
- The tested functions are linked from `cros_ec_proto.c`; this file does not implement production behavior itself.

## Integration Points

- The fake device emulates enough of `struct cros_ec_device` and `struct cros_ec_dev` for protocol helpers to run without a real bus driver.
- Scripted transfer queues capture outbound `struct cros_ec_command` data, allowing tests to validate ABI-level command construction.
- KUnit suite registration (`kunit_test_suite`) makes these tests discoverable by kernel test runners when the relevant config is enabled.

## Risks

- Tests rely on exact struct sizes, command versions, and EC result codes; ABI drift in Chrome EC headers may require coordinated updates.
- Some behavior is timing-sensitive in production but mocked synchronously here, so scheduling and sleep behavior are only indirectly covered.
- The fake EC object must stay aligned with fields used by `cros_ec_proto.c`; missing initialization can make failures look like protocol regressions.
- Large scenario tests can become brittle because protocol negotiation performs several sequential commands.

## Test/Build Signals

- The file itself is the primary test signal and ends with `MODULE_DESCRIPTION("Kunit tests for ChromeOS Embedded Controller protocol")`.
- Passing KUnit cases indicate correct command framing, error mapping, negotiation fallback, event parsing, and helper semantics for the covered scenarios.
- Build signal is successful compilation with KUnit and Chrome EC platform data enabled.
