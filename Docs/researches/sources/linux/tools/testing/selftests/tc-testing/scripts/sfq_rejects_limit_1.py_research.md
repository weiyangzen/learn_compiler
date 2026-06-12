# Research: sources/linux/tools/testing/selftests/tc-testing/scripts/sfq_rejects_limit_1.py

## Purpose
`sfq_rejects_limit_1.py` is a helper script for tc-testing that validates the kernel rejects an SFQ qdisc with `limit=1`. It bypasses iproute2 `tc` because tc itself refuses that limit before the request reaches the kernel.

## Important APIs/Data Structures
The script imports `IPRoute` from pyroute2 and `NetlinkError`. It reads the interface name from `sys.argv[1]`, resolves it with `link_lookup()`, then calls `ip.tc('add', 'sfq', ifidx, limit=1)`.

## Control Flow
The helper creates an `IPRoute` object, looks up the requested interface, and attempts to add an SFQ qdisc with limit 1. If the call succeeds, it exits `1` because the kernel accepted a value it should reject. If pyroute2 raises `NetlinkError`, it exits `0`.

## Dependencies
It depends on Python, pyroute2, kernel netlink qdisc support, and a valid interface name supplied by the invoking test.

## Integration Points
The tc-testing Makefile installs the `scripts` directory, making this helper available to JSON tests. Its exit code lets tests verify kernel-level validation that cannot be reached through iproute2 `tc`.

## Risks
`link_lookup()` returns a list, while pyroute2 `tc()` generally expects an ifindex integer; this helper relies on pyroute2 accepting the value as written or may need indexing in some versions. It treats any `NetlinkError` as the expected rejection, so unrelated netlink failures could look like a pass.

## Test/Build Signals
A zero exit code indicates the kernel rejected `limit=1`; exit `1` indicates it was unexpectedly accepted.
