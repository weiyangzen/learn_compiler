# Research: sources/linux/tools/testing/selftests/net/test_so_rcv.sh

## Purpose
This shell selftest verifies receive-side control message behavior for `SO_RCVPRIORITY` and `SO_RCVMARK` across IPv4 and IPv6 loopback traffic using helper binaries.

## Important APIs/Data Structures
- `HOSTS` lists `127.0.0.1` and `::1`.
- `TESTS` maps `SO_RCVPRIORITY` to `-P 2` and `SO_RCVMARK` to `-M 3`.
- `check_result()` tracks total and failed subtests.
- `so_rcv_listener` receives and validates cmsg data; `cmsg_sender` sends traffic with the matching mark or priority option.

## Control Flow
The script sources `lib.sh`, creates one namespace, and for each host and receive option starts `so_rcv_listener` in the namespace, waits briefly, runs `cmsg_sender`, then waits for the listener exit status. It records failures for sender or listener errors and exits `KSFT_PASS` only if all four combinations pass.

## Dependencies
Runtime dependencies include network namespaces from `lib.sh`, IPv4/IPv6 loopback inside the namespace, compiled `so_rcv_listener` and `cmsg_sender` helper binaries, and kernel support for receiving priority and mark control messages.

## Integration Points
This wrapper coordinates the two C helper programs and reports aggregate kselftest status. It does not inspect cmsgs itself; validation is delegated to the helpers.

## Risks
The script uses a fixed port `1234`, so a stale listener in the same namespace would collide, though the namespace is new. It waits a fixed 0.5 seconds for listener startup. Associative-array iteration order is unspecified, but result correctness does not depend on ordering.

## Test/Build Signals
The helper binaries must be built before running. Passing output ends with `OK - All 4 tests passed` and exits `KSFT_PASS`; failures report the count and exit `KSFT_FAIL`.
