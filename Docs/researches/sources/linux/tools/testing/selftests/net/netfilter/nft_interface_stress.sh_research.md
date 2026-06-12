# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_interface_stress.sh

## Purpose
`nft_interface_stress.sh` tortures nftables netdevice notifier handling by rapidly renaming interfaces while netdev-family chains and flowtables reference those names. It also tests wildcard flowtable device tracking under concurrent dummy device creation/deletion.

## Important APIs/Data Structures
The topology uses client `nsc`, router `nsr`, and server `nss` namespaces with veth pairs `cr0/rc0` and `sr0/rs0`. The generated nft ruleset creates ten netdev ingress chains for `rcN`/`rsN`, ten IP flowtables `ft_N`, and forward rules adding TCP flows to matching flowtables. Runtime is derived from `kselftest_timeout` and capped at 48 seconds.

## Control Flow
After setup, a background loop continuously renames router interfaces through suffixes 0-9. Additional background processes run `nft list ruleset` and `nft monitor`. An iperf3 server/client transfer runs during the stress window. The script then kills background jobs, optionally tests wildcard `devices = { wild* }` by creating/deleting dummy interfaces concurrently, and checks taint, throughput, and kmemleak state.

## Dependencies
It requires `nft`, `iperf3`, `ip`, namespace/veth/dummy support, IPv4 forwarding, and optional `/sys/kernel/debug/kmemleak` access.

## Integration Points
The test targets kernel nftables notifier paths that update netdev hooks and flowtable device references as interfaces are renamed or added/deleted.

## Risks
It intentionally creates high churn in interface registration and nft monitoring, so failures may manifest as taint, zero throughput, command errors, or kmemleak output. Wildcard flowtable syntax may be unsupported by the host nft/kernel and is skipped separately.

## Test/Build Signals
Success exits `ksft_pass` after nonzero iperf throughput, unchanged taint, and empty kmemleak. Failures print `FAIL: Kernel is tainted!`, `FAIL: Zero throughput in iperf3`, or `FAIL: non-empty kmemleak report`.
