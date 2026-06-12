# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_conntrack_helper.sh

## Purpose
`nft_conntrack_helper.sh` tests FTP conntrack helper assignment through nftables rules and verifies that automatic helper assignment does not attach helpers when tested under the configured expectations.

## Important APIs/Data Structures
The script uses namespaces `ns1` and `ns2`, IPv4/IPv6 veth addresses, nft `ct helper ftp` objects in `ip`, `ip6`, or `inet` tables, `socat` TCP listeners, and `conntrack -L` checks for `helper=ftp`.

## Control Flow
It creates a veth pair, loads helper-setting rules in `ns1` and `ns2`, runs `test_helper 2121 0` to verify explicit nft helper assignment, enables `net.netfilter.nf_conntrack_helper=1` in both namespaces, then runs `test_helper 21 1` to validate auto-assignment behavior. Each helper test covers IPv4 and, when supported, IPv6.

## Dependencies
It requires `socat`, `conntrack`, `nft`, namespace/veth support, FTP conntrack helper support, and IPv6 support for full coverage.

## Integration Points
The test checks both sides of a TCP connection by inspecting conntrack state in each namespace after generated traffic.

## Risks
The function-local `autoassign` variable is indirectly used by `check_for_helper()` through shell scoping, which works in Bash but is fragile. IPv6 coverage is skipped if ip6 helper rules cannot be loaded.

## Test/Build Signals
Pass/fail lines state whether each namespace shows or does not show an FTP helper for IPv4/IPv6. Any unexpected helper state sets `ret=1`.
