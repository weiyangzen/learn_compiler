# Research: sources/linux/drivers/platform/chrome/cros_ec_proto_test_util.h

## Purpose

This header declares the KUnit mock interface used by ChromeOS EC protocol tests. It defines the transfer mock record format, shared counters/defaults, scripted transfer queue helpers, mock readmem state, and reset entry point.

## Important APIs/Data Structures

- `struct ec_xfer_mock` records one scripted transfer, including list linkage, owning KUnit test, captured input data, scripted return/result/output data, output length, and a trailing `struct cros_ec_command` snapshot.
- `cros_kunit_ec_xfer_mock()`, `cros_kunit_ec_cmd_xfer_mock()`, and `cros_kunit_ec_pkt_xfer_mock()` are suitable for `struct cros_ec_device` xfer callbacks.
- `cros_kunit_ec_xfer_mock_add()` and `cros_kunit_ec_xfer_mock_addx()` enqueue success or custom transfer responses.
- `cros_kunit_ec_xfer_mock_next()` retrieves consumed transfer records.
- `cros_kunit_readmem_mock()` and its extern globals support legacy memory-map fallback tests.
- `cros_kunit_mock_reset()` resets all shared mock state.

## Control Flow

- Test files include this header, reset global state during setup, install mock callbacks into fake EC devices, enqueue responses, run production protocol helpers, and then inspect consumed `ec_xfer_mock` entries.
- The flexible-array placement of `msg` is documented in comments because `struct cros_ec_command` ends with flexible command data.

## Dependencies

- `<linux/platform_data/cros_ec_proto.h>` for `struct cros_ec_device` and `struct cros_ec_command`.
- KUnit types are referenced via `struct kunit`; the implementation includes the KUnit header.
- Linux list types are used in `struct ec_xfer_mock`.

## Integration Points

- Companion implementation is `cros_ec_proto_test_util.c`.
- Primary consumer is `cros_ec_proto_test.c`.
- The declarations mirror production callback signatures so tests can assign the mocks directly to EC device function pointers.

## Risks

- Global extern state is convenient but requires strict reset to prevent cross-test contamination.
- The trailing `struct cros_ec_command` must remain last; moving fields after it would break memory layout assumptions.
- Header users must include appropriate KUnit/list definitions through their own includes or the implementation context.

## Test/Build Signals

- Build success with `cros_ec_proto_test.c` verifies that the mock API signatures match production callback signatures.
- KUnit tests that inspect captured mocks validate that the header's struct layout is usable for scripted command verification.
