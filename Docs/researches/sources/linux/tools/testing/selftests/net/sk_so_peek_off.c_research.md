# Research: sources/linux/tools/testing/selftests/net/sk_so_peek_off.c

## Purpose
`sk_so_peek_off.c` tests `SO_PEEK_OFF` support and behavior for TCP and UDP over IPv4 and IPv6. It verifies that peeking advances the socket peek offset and that consuming data resets the offset appropriately.

## Important APIs and Data Structures
Important functions are `sk_peek_offset_probe`, `sk_peek_offset_set`, `sk_peek_offset_get`, `sk_peek_offset_test`, and `do_test`. The test uses a small two-byte payload, two sockets per protocol/address-family pair, and kselftest constants from `kselftest.h`.

## Control Flow
For each protocol, `do_test` probes IPv4 and IPv6 support by attempting `setsockopt(SO_PEEK_OFF)`. Supported families run `sk_peek_offset_test`, which creates a connected TCP or UDP pair, confirms the initial offset is `-1`, sets it to `0`, sends `ab`, peeks one byte and then the remaining byte, verifies offset progression to `1` and `2`, consumes the message with `MSG_TRUNC`, and verifies the offset returns to `0`.

## Dependencies
It depends on `SO_PEEK_OFF`, TCP and UDP sockets, IPv4/IPv6 loopback binding, `MSG_PEEK`, `MSG_TRUNC`, and kselftest reporting helpers.

## Integration Points
The binary is a direct socket API regression test. It uses kselftest return codes so unsupported `SO_PEEK_OFF` can skip rather than fail.

## Risks
The final `main` returns pass unless either TCP or UDP returns `KSFT_FAIL`; if a protocol returns skip, the overall exit can still be pass. The test assumes a two-byte message is delivered as a single logical datagram/stream segment for the peeking checks.

## Test/Build Signals
Supported passing cases print `<proto> with MSG_PEEK_OFF works correctly` and exit `KSFT_PASS`. Unsupported families print `<proto> does not support SO_PEEK_OFF`. Any offset or data mismatch returns `KSFT_FAIL`.
