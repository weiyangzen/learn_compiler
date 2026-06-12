# Research: sources/linux/tools/testing/selftests/net/can/test_raw_filter.c

## Purpose
`test_raw_filter.c` verifies Linux CAN RAW socket filtering for standard frame format, extended frame format, and remote-transmission-request flags. It sends four CAN frames per test case and checks that only frames matching the configured `can_filter` are received.

## Important APIs and Data Structures
The test uses `PF_CAN`, `SOCK_RAW`, `CAN_RAW`, `struct sockaddr_can`, `struct ifreq`, `struct can_frame`, and `struct can_filter`. It uses kselftest harness fixtures and variants: `FIXTURE(can_filters)`, `FIXTURE_VARIANT(can_filters)`, multiple `FIXTURE_VARIANT_ADD()` cases, and `TEST_F(can_filters, test_filter)`.

The global `CANIF` is populated from the `CANIF` environment variable. Each fixture variant contains a testcase byte, filter `id`, filter `mask`, expected receive count, and expected CAN ID flags.

## Control Flow
The fixture setup creates a CAN RAW socket, resolves the interface index with `SIOCGIFINDEX`, enables `CAN_RAW_RECV_OWN_MSGS`, and binds to the interface. Each variant installs one raw filter with `CAN_RAW_FILTER`, sends four frames with all combinations of base ID, RTR, EFF, and EFF|RTR, then repeatedly waits with `select()` for expected frames. The final iteration expects timeout, proving no extra frames passed the filter.

## Dependencies
The test depends on Linux CAN UAPI headers, a configured CAN or vcan interface, and `kselftest_harness.h`. It expects the wrapper script to export `CANIF`.

## Integration Points
`test_raw_filter.sh` sets up `vcan0` by default or a physical CAN interface, exports `CANIF`, and runs this binary. The Makefile builds the binary as `TEST_GEN_FILES`.

## Risks
The receive-order assertions assume looped-back frames arrive in send order. Timeouts are fixed at 50 ms and may be tight on heavily loaded systems. `strncpy()` copies the interface name, so overly long names may be truncated before `SIOCGIFINDEX`.

## Test and Build Signals
Build success requires CAN UAPI headers and kselftest harness support. Runtime pass requires all 18 filter variants to receive the expected frame counts and flags. Missing `CANIF` returns `KSFT_FAIL`.
