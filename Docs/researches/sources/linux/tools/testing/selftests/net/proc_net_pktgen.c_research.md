# Research: sources/linux/tools/testing/selftests/net/proc_net_pktgen.c

## Purpose

`proc_net_pktgen.c` is a kselftest harness program for the `/proc/net/pktgen` control interface. It verifies accepted and rejected writes to pktgen controller, thread, and per-device proc files, with coverage across common pktgen command parsers and boundary cases.

## Important APIs/Data Structures

- Static command strings define valid, invalid, legacy, and boundary pktgen commands.
- `FIXTURE(proc_net_pktgen)` stores file descriptors for `/proc/net/pktgen/pgctrl`, `/proc/net/pktgen/kpktgend_0`, and `/proc/net/pktgen/lo@0`.
- `FIXTURE_SETUP` modprobes `pktgen`, opens proc entries, and registers `lo@0`.
- `FIXTURE_TEARDOWN` removes all thread devices and closes descriptors.
- `TEST_F` cases write command strings and assert returned byte counts or `errno` values.

## Control Flow

The harness setup loads pktgen, opens the controller and CPU-0 thread proc entries, writes `add_device lo@0`, and opens the created device file. Each test writes one class of command to the relevant fd. Invalid controller, thread, and device commands are tested at every prefix length. Valid commands are tested with and without trailing NUL where relevant. Boundary tests expect `EINVAL`, `E2BIG`, or `EOPNOTSUPP` for unsupported values. The teardown writes `rem_device_all` and closes all descriptors.

## Dependencies

The file depends on `kselftest_harness.h`, root or sufficient privileges for pktgen proc access, `modprobe`, `CONFIG_NET_PKTGEN`, loopback availability, and sometimes kernel support for command-specific features such as XFRM for `spi`.

## Integration Points

It integrates directly with the kernel pktgen procfs ABI. The test is intentionally user-visible: it treats successful writes, partial command writes, parser errors, and command-specific errno behavior as the contract.

## Risks

The test can be brittle when pktgen parser behavior changes while remaining user-compatible. It assumes `kpktgend_0` exists and that `lo@0` is not already registered. Running concurrently with other pktgen users can cause setup failures or altered state. Some commands accept nonsensical values because the current ABI does, so "fixing" parser strictness may break the test.

## Test/Build Signals

`TEST_HARNESS_MAIN` drives all fixture tests. Passing output means all expected write lengths and errno values matched. Setup failures report missing `CONFIG_NET_PKTGEN` or an already registered loopback pktgen device.
