# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lwt_helpers.h

## Purpose
Provides shared utilities for LWT BPF networking selftests. It wraps network namespace lifecycle and packet-capture waiting logic used by LWT redirect/reroute tests.

## Important APIs/data structures
Defines `log_err`, `RUN_TEST(name)`, `netns_create()`, `netns_delete()`, `ICMP_PAYLOAD_SIZE`, `filter_t`, `__expect_icmp_ipv4()`, and `wait_for_packet()`. `RUN_TEST` expects a `NETNS` macro and calls a matching `test_<name>()` function inside that namespace.

## Control flow
`RUN_TEST` starts a named subtest, creates the namespace, switches into it through `open_netns(NETNS)`, runs the test body, closes the namespace token, and deletes the namespace. `wait_for_packet()` repeatedly selects on a fd, reads packets, and applies an optional filter until a matching packet, timeout, or error occurs.

## Dependencies
Depends on `ip netns`, namespace helpers from `test_progs.h`, Linux ICMP/IP headers, and callers defining `NETNS` before including the header.

## Integration points
This header is included by LWT tests that need isolated netns setup and ICMP packet validation. It centralizes repeated packet-wait behavior.

## Risks
Because it is a header with static helpers and macros, caller-defined symbols and namespace names matter. `select()` mutates timeouts, so the helper copies the timeout each loop. Spurious packets are tolerated only up to five reads.

## Test/build signals
There is no standalone test entry point. Build success means callers compiled the macros/helpers correctly; runtime signals come from callers observing `ASSERT_OK`, `ASSERT_OK_PTR`, and `wait_for_packet()` return values.
