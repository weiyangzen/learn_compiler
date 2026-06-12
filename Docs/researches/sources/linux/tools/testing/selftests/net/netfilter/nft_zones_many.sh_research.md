# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_zones_many.sh

## Purpose
This shell selftest stresses conntrack insertion when many otherwise identical packets or ctnetlink entries are assigned distinct conntrack zones. It is focused on insertion performance and correctness at high zone counts.

## Important APIs/Data Structures
The script uses one namespace `ns1`, an nft `inet raw` table, a `rndzone` map keyed by `numgen inc mod`, and an output hook rule that assigns UDP packets to zones. `test_zones()` drives packet-path insertion; `test_conntrack_tool()` drives explicit `conntrack -I` insertion for comparison.

## Control Flow
After checking `nft` and `socat`, the script creates `ns1`, optionally detects `conntrack`, and calls `test_zones` with `2000` zones or `500` on slow machines. It fills the nft zone map, sends batches of 1000 UDP datagrams with the same tuple to localhost, and checks conntrack count if available. It then optionally flushes and inserts equivalent entries via ctnetlink one zone at a time.

## Dependencies
Runtime dependencies are `nft`, `socat`, `ip`, `dd`, `date`, and optionally `conntrack`. Kernel requirements include nftables maps, `numgen`, conntrack zones, UDP conntrack, and network namespace support.

## Integration Points
This is a netfilter scalability probe for the packet path and ctnetlink userspace API. `KSFT_MACHINE_SLOW=yes` lowers the workload.

## Risks
The test is performance-sensitive and can run for a noticeable time on debug kernels. It relies on conntrack timeouts to keep entries alive and on enough conntrack table capacity for the requested zone count.

## Test/Build Signals
Success prints batch timing and final insertion counts. Missing `conntrack` skips only the ctnetlink insertion portion if packet-path insertion passed. No build step is needed.
