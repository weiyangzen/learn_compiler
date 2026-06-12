# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_meta.sh

## Purpose
This shell selftest validates nftables `meta` expressions on loopback traffic. It checks input and output metadata matches for interface index/name/group/type, protocol family, L4 protocol, packet mark, socket UID/GID, CPU, and time windows.

## Important APIs/Data Structures
The test uses a temporary network namespace `ns0-$sfx`, an `inet filter` nftables table, named counters, and nft rules using `meta iif`, `iifname`, `iifgroup`, `iiftype`, `nfproto`, `l4proto`, `mark`, `cpu`, `time`, `oif`, `skuid`, and `skgid`. `check_one_counter()` and `check_lo_counters()` are the main assertion helpers.

## Control Flow
The script checks for `nft`, creates a namespace, configures loopback, installs counters and input/output rules, and sends a marked ICMP ping to `127.0.0.1`. It first confirms counters are zero, then verifies expected packet counts after the ping. It resets counters, pins the shell to CPU 0 with `taskset`, sends another ping, and checks the CPU metadata counter.

## Dependencies
Runtime dependencies are `bash`, `ip`, `nft`, `ping`, `grep`, `date`, and `taskset`. The kernel must support network namespaces, nftables inet tables, nft meta expressions, and packet mark matching.

## Integration Points
This is a kselftest-style netfilter script. It uses exit code `4` for skipped tests and relies on namespace-local nftables state so it can run without modifying host rulesets.

## Risks
The CPU counter check assumes packets are processed on CPU 0 after `taskset`; scheduler or namespace execution details could make this sensitive. The time-window checks depend on local year computation and nft time expression support.

## Test/Build Signals
Success prints `OK: nftables meta iif/oif counters at expected values` and `OK: nftables meta cpu counter at expected values`; failures print counter details and exit nonzero. No build step is required.
