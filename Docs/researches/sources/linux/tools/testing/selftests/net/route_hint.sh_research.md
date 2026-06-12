# Research: sources/linux/tools/testing/selftests/net/route_hint.sh

## Purpose

`route_hint.sh` tests that directed broadcast routes use the destination hint mechanism efficiently. It sends many broadcast-targeted TCP packets and checks the server namespace's `in_brd` statistic does not grow excessively.

## Important APIs/Data Structures

- `CLIENT_IP4`, `SERVER_IP4`, and `BROADCAST_ADDRESS` define the veth subnet and directed broadcast.
- `setup()` creates client/server namespaces, a veth pair, addresses, offload settings, and GRO/NAPI tuning.
- `directed_bcast_hint_test()` samples `lnstat -j` before and after traffic and computes the delta.
- `cleanup()` deletes the veth and namespaces.

## Control Flow

The script checks for `mausezahn`, `jq`, and `bc`, installs cleanup, runs setup, then executes the directed broadcast test. The traffic generator sends TCP frames from the client to `192.168.0.255` with broadcast Ethernet destination. After a delay, the script compares `in_brd` delta against a threshold of 100 and exits with pass or fail.

## Dependencies

It depends on `lib.sh`, root privileges, network namespaces, veth, `ethtool`, `mausezahn`, `lnstat`, `jq`, `bc`, and sysfs writes for GRO flush/deferred hard IRQ settings.

## Integration Points

The test exercises route hint behavior through observable IP statistics rather than direct kernel instrumentation. It integrates with kselftest status codes from `lib.sh`.

## Risks

The threshold is behavioral and may be sensitive to offload, GRO, NAPI, and timing. Missing optional tools cause skips. Statistic parsing depends on `lnstat -j` JSON keys.

## Test/Build Signals

Success prints `[ OK ]` and exits with `ksft_pass`. Excess `in_brd` delta prints `[FAIL] expected in_brd to be under 100` and exits with `ksft_fail`.
