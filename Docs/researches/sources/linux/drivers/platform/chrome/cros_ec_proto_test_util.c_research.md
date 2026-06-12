# Research: sources/linux/drivers/platform/chrome/cros_ec_proto_test_util.c

## Purpose

This file implements reusable mocks for ChromeOS EC protocol KUnit tests. It provides scripted command-transfer queues, callback counters for proto2/proto3 xfer paths, a mock readmem callback, and reset logic so tests can isolate each protocol scenario.

## Important APIs/Data Structures

- `cros_kunit_ec_xfer_mock()` is the core fake transfer routine; it consumes queued `struct ec_xfer_mock` entries or returns configurable default result/return values.
- `cros_kunit_ec_cmd_xfer_mock()` and `cros_kunit_ec_pkt_xfer_mock()` wrap the core mock and count calls to legacy and packet transfer callbacks.
- `cros_kunit_ec_xfer_mock_add()` and `cros_kunit_ec_xfer_mock_addx()` enqueue scripted responses for later consumption.
- `cros_kunit_ec_xfer_mock_next()` returns consumed mock entries so tests can inspect captured input command data.
- `cros_kunit_readmem_mock()` records the offset and copies predetermined bytes for LPC memory-map fallback tests.
- Global default and counter variables are declared in the companion header.

## Control Flow

- Test setup calls `cros_kunit_mock_reset()` to initialize the two mock lists and reset counters/defaults.
- A test enqueues one or more mocks. During protocol API execution, the fake xfer callback pops the first queued mock, snapshots command metadata and outbound data, fills the caller command result/data from scripted output, and moves the mock to the consumed list.
- If no mock is queued, the fake xfer callback returns `cros_kunit_ec_xfer_mock_default_ret` and sets `msg->result` to `cros_kunit_ec_xfer_mock_default_result`.
- Tests inspect consumed calls with `cros_kunit_ec_xfer_mock_next()`.
- Readmem tests set `cros_kunit_readmem_mock_data` and `cros_kunit_readmem_mock_ret`; the mock records the requested offset and copies the requested byte count.

## Dependencies

- KUnit allocation helpers such as `kunit_kzalloc()`.
- Linux list utilities and `min()`.
- Chrome EC protocol and command structures.
- Local declarations in `cros_ec_proto_test_util.h`.

## Integration Points

- Used by `cros_ec_proto_test.c` as fake implementations for `ec_dev->cmd_xfer`, `ec_dev->pkt_xfer`, and `ec_dev->cmd_readmem`.
- The captured `struct ec_xfer_mock::msg` plus optional `i_data` gives tests access to command fields after the production helper mutates them.
- The helper queues model sequential EC command exchanges such as protocol discovery and in-progress polling.

## Risks

- The mock copies up to `min(msg->insize, mock->o_data_len)`; tests expecting overrun or exact EC truncation behavior need to account for this simplification.
- Global state means reset discipline is mandatory between tests.
- `cros_kunit_readmem_mock()` assumes `cros_kunit_readmem_mock_data` is non-null and large enough when invoked.
- The mock cannot model asynchronous transport races or bus-level framing errors beyond scripted return codes.

## Test/Build Signals

- Successful KUnit builds require this utility to link with the protocol test suite.
- Passing protocol tests imply the mock queues correctly capture command requests and return scripted responses.
- Counter variables provide direct assertions that v2/v3 transfer callback selection occurred as expected.
