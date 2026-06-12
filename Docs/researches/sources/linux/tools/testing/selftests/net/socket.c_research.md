# Research: sources/linux/tools/testing/selftests/net/socket.c

## Purpose
`socket.c` checks basic socket domain/type/protocol validation for IPv4 TCP and UDP combinations, plus an invalid address family case.

## Important APIs and Data Structures
`struct socket_testcase` defines `domain`, `type`, `protocol`, expected result, and whether `EAFNOSUPPORT` is acceptable. The static `tests` array covers invalid `AF_MAX`, valid TCP, invalid UDP-with-TCP-protocol, valid UDP, and invalid TCP-with-UDP-protocol.

## Control Flow
`run_tests` iterates the test array, calls `socket`, compares failures against expected errno values, closes successful descriptors, and reports the first mismatch. `main` returns the result from `run_tests`.

## Dependencies
It depends on libc socket APIs, IPv4 TCP/UDP protocol support, and kselftest `ARRAY_SIZE`. Some valid protocol cases permit `EAFNOSUPPORT` to avoid failing kernels without the protocol configured.

## Integration Points
This binary is run by `run_netsocktests`, which converts its exit status into `[PASS]` or `[FAIL]` output.

## Risks
The failure message in the success-when-error-expected path says `expected success got err`, which is textually inverted for that branch. The test only checks socket creation, not bind/connect/send behavior.

## Test/Build Signals
Success exits `0` silently. On mismatch it prints the socket tuple, expected errno text, and observed errno text, then exits nonzero.
