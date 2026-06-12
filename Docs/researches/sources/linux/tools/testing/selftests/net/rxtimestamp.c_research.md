# Research: sources/linux/tools/testing/selftests/net/rxtimestamp.c

## Purpose
`rxtimestamp.c` validates receive timestamp control-message behavior for raw IP, UDP, and TCP sockets over IPv4 and IPv6. It checks combinations of `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, and `SO_TIMESTAMPING` against the expected `SCM_*` ancillary data.

## Important APIs and Data Structures
`struct options` stores socket option selections, `struct tstamps` records expected and actual timestamp classes, `struct socket_type` describes protocol variants, and `struct test_case` combines options with expectations. Static arrays `socket_types`, `test_cases`, and `sof_flags` define the test matrix. Important helpers include `print_test_case`, `do_send`, `do_recv`, `config_so_flags`, and `run_test_case`.

## Control Flow
`main` parses options for protocol selection, test selection, payload size, IPv4/IPv6 selection, list mode, and strict mode. It iterates enabled socket types and test cases. Each case creates source and destination sockets, binds and connects them, accepts for TCP, configures timestamp options on the receiving socket, sends a payload, receives it with `recvmsg`, inspects ancillary data, and counts failures.

## Dependencies
The test depends on libc socket APIs, raw socket support for the IP protocol case, Linux timestamp socket options from `linux/net_tstamp.h`, `linux/errqueue.h`, and kselftest `ARRAY_SIZE` support from `kselftest.h`. `rxtimestamp.sh` normally runs it inside a network namespace.

## Integration Points
It is a compiled selftest binary wrapped by `rxtimestamp.sh`. The command-line interface allows kselftest infrastructure or developers to narrow a failure to a protocol, IP version, operation size, or individual test number.

## Risks
Raw sockets generally require privileges, so direct unprivileged runs may fail. The code sleeps briefly after `SO_TIMESTAMPING` because option effects are asynchronous, making it somewhat timing-sensitive. Non-strict mode downgrades one software timestamping expectation to a warning, which can mask environment-specific behavior.

## Test/Build Signals
`--list_tests` prints the matrix. A successful full run prints `PASSED.` and exits `0`; the exit status equals the number of failed cases otherwise. Errors from socket setup or unexpected ancillary data terminate through `error(1, ...)`.
