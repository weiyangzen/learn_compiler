# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_reverse_clash.sh

## Purpose
`conntrack_reverse_clash.sh` verifies that conntrack/NAT null bindings do not accidentally perform SNAT during reverse tuple clash conditions.

## Important APIs/Data Structures
It creates a single namespace `ns0`, installs an nftables `ip nat` POSTROUTING chain with a `masquerade` rule on unmatched output interface `nomatch`, and runs `./conntrack_reverse_clash` while a background loop repeatedly flushes conntrack.

## Control Flow
After checking tools and setting cleanup, the script creates the namespace, loads the NAT rule, starts `do_flush()` for five seconds, and executes the C helper inside the namespace. It reports pass if the helper observes stable UDP ports.

## Dependencies
It requires `nft`, `conntrack`, namespace support, and the built `conntrack_reverse_clash` helper.

## Integration Points
The script supplies the NAT null-binding condition described in the helper comments and adds concurrent conntrack flushing to widen the race window.

## Risks
The background flush process is not explicitly waited or killed, relying on its short bounded runtime and namespace cleanup. Race coverage depends on timing.

## Test/Build Signals
Success prints `PASS: No SNAT performed for null bindings`. Failure prints conntrack table/statistics and exits `1`.
