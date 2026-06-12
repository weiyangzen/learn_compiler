# Research: sources/linux/samples/pktgen/pktgen_sample03_burst_single_flow.sh

## Purpose
Exercise high-rate single-flow pktgen transmission using pktgen `burst` support to reduce transmit doorbell overhead.

## Important APIs/Data Structures
Relies on `pg_ctrl`, `pg_thread`, `pg_set`, and shared parameter parsing. Important settings include `QUEUE_MAP_CPU`, `burst`, `clone_skb`, `count`, fixed destination IP/MAC, optional UDP destination range, and optional `UDPCSUM`.

## Control Flow
The script loads helpers, sets defaults (`BURST=32`, `COUNT=0`), validates target parameters, resets pktgen unless appending, configures one `DEV@thread` entry per selected thread, conditionally writes the burst value, starts transmission, and prints result summaries.

## Dependencies
Requires a kernel with pktgen burst support, root privileges, `/proc/net/pktgen`, and the local pktgen includes.

## Integration Points
Targets pktgen's direct driver transmit path with `xmit_more`-style batching rather than randomized flow distribution.

## Risks
Designed to overload a single receive-side flow; not representative of multi-flow hashing. `COUNT=0` runs until interrupted.

## Test/Build Signals
No build step. Operational signal is per-device `Result:` output and observable packet rate.
