# Research: sources/linux/tools/testing/selftests/net/reuseaddr_conflict.c

## Purpose

`reuseaddr_conflict.c` tests a TCP bind conflict regression involving IPv4 `SO_REUSEADDR`, IPv6 `IPV6_V6ONLY`, and wildcard binds. It ensures an IPv6 wildcard socket does not incorrectly reset IPv4 bind conflict state for an already listening specific IPv4 socket.

## Important APIs/Data Structures

- `PORT` is fixed at 9999.
- `open_port(ipv6, any)` creates an IPv4 or IPv6 TCP socket, sets `SO_REUSEADDR`, optionally sets `IPV6_V6ONLY`, binds either wildcard or `127.0.0.1`, and listens for non-wildcard sockets.
- `main()` sequences the regression scenario and asserts expected bind failures.

## Control Flow

The program first opens a listening IPv4 socket on `127.0.0.1:9999`. It then verifies an IPv4 wildcard bind fails. It opens an IPv6-v6only wildcard socket successfully, verifies IPv4 wildcard still fails, closes the IPv6 socket, and verifies IPv4 wildcard still fails. Any unexpected success or failure terminates via `error()`.

## Dependencies

It depends on IPv4 and IPv6 TCP sockets, loopback, `SO_REUSEADDR`, `IPV6_V6ONLY`, and standard socket APIs.

## Integration Points

The test targets inet bind bucket conflict handling for mixed IPv4/IPv6 sockets. It is meant to be run as a networking selftest binary.

## Risks

The fixed port can collide if run outside an isolated environment. Error messages mention "reuseport" in places even though the option used is `SO_REUSEADDR`, which can confuse log readers. The test assumes IPv6 is available.

## Test/Build Signals

Success prints `Success` and exits zero. Any unexpected bind/listen result exits nonzero with a specific error message.
