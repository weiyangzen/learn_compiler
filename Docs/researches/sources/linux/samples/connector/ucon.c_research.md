# Research: sources/linux/samples/connector/ucon.c

## Purpose

Userspace connector sample that subscribes to the cn_test connector id, dumps received messages, and optionally sends bursts of test messages.

## Important APIs and Data Structures

Uses PF_NETLINK/SOCK_DGRAM with `NETLINK_CONNECTOR`, `struct nlmsghdr`, `struct cn_msg`, `bind()`, `poll()`, `recv()`, `send()`, getopt `-s`, and optional output-file logging.

## Control Flow

The program parses `-s` and an optional output file, opens and binds a connector netlink socket with all groups, and either sends ten batches of 1000 empty cn_test messages or polls forever for netlink messages. Received `NLMSG_DONE` messages are decoded as `cn_msg` and printed with timestamps.

## Dependencies

Depends on userspace kernel headers for `linux/connector.h`, netlink constants, libc socket/poll APIs, and a loaded kernel `cn_test` module using matching `CN_TEST_IDX` and `CN_TEST_VAL`.

## Integration Points

Designed as the userspace peer for `cn_test.c`; the sample Makefile builds it as `ucon` when the compiler can link userspace programs.

## Risks

The fixed 128-byte send buffer assumes small payloads; `nl_groups = -1` is broad; message id constants must match the kernel sample; the receive loop is indefinite until interrupted or errors occur.

## Test and Build Signals

Build signal is successful user program link with installed headers. Runtime signal is output from periodic cn_test messages and successful `ucon -s` traffic observed in kernel logs.
