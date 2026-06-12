# Research: sources/linux/tools/testing/selftests/net/netlink-dumps.c

## Purpose
This C kselftest validates netlink dump behavior around extended ACKs, in-progress dump socket closure, and reference handling through message queues. It targets route netlink and generic netlink dump robustness.

## Important APIs/Data Structures
The file uses `kselftest_harness.h`, netlink headers, and YNL attribute helpers. `struct ext_ack` stores parsed error, attribute offset, missing type/nest, and message. `nl_get_extack()` walks netlink responses and extracts `NLMSGERR_ATTR_*` fields. Static request structs define an invalid `RTM_GETNEIGH` dump and a generic netlink `CTRL_CMD_GETPOLICY` dump.

## Control Flow
`TEST(dump_extack)` opens `NETLINK_ROUTE`, enables `NETLINK_CAP_ACK`, `NETLINK_EXT_ACK`, and strict checking, floods invalid neighbor dump requests, observes an `ENOBUFS`, then confirms later responses still carry useful extack data. `TEST(test_sanity)` verifies the policy dump spans multiple messages. `TEST(close_in_progress)` closes a generic netlink socket with a dump in progress. `TEST(close_with_ref)` also attaches an mqueue notification reference before closing.

## Dependencies
Build requires kernel UAPI headers, kselftest harness headers, and `ynl.h`. Runtime requires netlink route/generic sockets and POSIX message queue syscalls.

## Integration Points
The test integrates low-level raw netlink message construction with the kselftest harness. It verifies behavior used by higher-level YNL/netlink tests and kernel dump cleanup paths.

## Risks
The extack flood relies on buffer pressure behavior and may be sensitive to socket buffer sizing. The message queue reference test uses a fixed short sleep to allow notification cleanup paths to run.

## Test/Build Signals
The harness reports individual test pass/fail results through `TEST_HARNESS_MAIN`. Build failures indicate missing headers or libraries; runtime assertion failures identify netlink dump or extack regressions.
