# Research: sources/linux/tools/testing/selftests/net/fq_band_pktlimit.sh

## Purpose
Verifies that the FQ qdisc enforces packet limits per band. It queues delayed IPv6 UDP packets, sends multiple bursts into the same and different bands, and checks qdisc statistics for expected queued/sent/drop counts.

## Important APIs/data structures
The script has a small `die` helper and otherwise runs commands linearly. It uses a dummy interface, IPv6 route `fdaa::/64`, `tc qdisc fq` with `limit 10`, delayed sends via `cmsg_sender` and `SO_TXTIME`, and `tc -s qdisc` output lines beginning with `Sent`.

## Control flow
If invoked without arguments, it re-executes itself under `./in_netns.sh`. Inside the private namespace, it configures `dummy0`, installs FQ, sends three bursts, sleeps past the transmit delay, prints collected stats, and greps for expected values.

## Dependencies
Requires `in_netns.sh`, `cmsg_sender`, `ip`, `tc`, IPv6 support, and root/network namespace privileges provided by kselftest.

## Integration points
It is a focused qdisc selftest rather than a forwarding topology test. It integrates userspace timestamped packet sending with kernel FQ scheduler accounting.

## Risks
The test parses human-readable `tc` output, so formatting changes can break it. Timing depends on `DELAY=400000` microseconds and `sleep 0.6`; slow or heavily loaded systems may affect queue drain observations.

## Test/build signals
Expected stats are dropped counts 10, 30, and 40 after the first three bursts, then 20 packets sent with 40 dropped after the delay. Any mismatch exits through `die`.
