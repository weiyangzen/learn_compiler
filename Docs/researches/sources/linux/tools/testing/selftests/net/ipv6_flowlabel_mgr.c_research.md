# Research: sources/linux/tools/testing/selftests/net/ipv6_flowlabel_mgr.c

## Purpose
This executable validates `IPV6_FLOWLABEL_MGR` management semantics for creating, getting, sharing, exclusively owning, releasing, lingering, user-private, and process-private IPv6 flowlabels.

## Important APIs and Data Structures
`flowlabel_get()` and `flowlabel_put()` wrap `setsockopt(SOL_IPV6, IPV6_FLOWLABEL_MGR, ...)` with `struct in6_flowlabel_req`. Macros `expect_pass()` and `expect_fail()` turn expected syscall outcomes into test assertions. Options enable verbose explanations and a long-running linger reuse check.

## Control Flow
`main()` opens an IPv6 datagram socket and calls `run_tests()`. The test verifies failures for nonexistent labels and invalid 20-bit labels, reference counting for normal labels, exclusive label rejection, optional linger behavior after release, user-private sharing across same-UID processes but not after `setuid()`, and process-private visibility rejection across `fork()`.

## Dependencies
It depends on IPv6 flowlabel manager kernel support, fork/wait behavior, optional ability to `setuid(USHRT_MAX)`, and Linux flowlabel UAPI constants.

## Integration Points
`ipv6_flowlabel.sh` runs it in a fresh namespace before datapath flowlabel tests. It focuses on manager behavior rather than packet send/receive.

## Risks
The long-running linger mode sleeps for more than twice `FL_MIN_LINGER`, so it is intentionally not used by the default wrapper. The child UID test is skipped informally if `setuid()` fails.

## Test/Build Signals
Build requires flowlabel definitions from Linux headers or local fallback option values. Runtime pass prints `[OK]` lines for each expected condition; any unexpected result exits via `error(1, ...)`.
