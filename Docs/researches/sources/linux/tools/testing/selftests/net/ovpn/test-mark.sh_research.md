# Research: sources/linux/tools/testing/selftests/net/ovpn/test-mark.sh

## Purpose
This OpenVPN selftest verifies that the server-side UDP socket can be created with a firewall mark and that nftables can match and drop the marked encrypted output traffic.

## Important APIs/Data Structures
Local functions include `ovpn_mark_prepare_network`, `ovpn_mark_run_baseline_traffic`, `ovpn_mark_add_drop_rule`, `ovpn_mark_verify_drop_traffic`, `ovpn_mark_remove_drop_rule`, and `ovpn_mark_verify_traffic_recovery`. Key variables are `MARK=1056` and `MARK_DROP_COUNTER`.

## Control Flow
The script creates peer namespaces, configures peers 0 through 3, uses `ovpn-cli new_multi_peer` with the mark argument, confirms baseline pings, installs an nft output-chain drop rule matching `meta mark`, verifies ping failure and packet counters, removes the rule, and verifies traffic recovers.

## Dependencies
It depends on `common.sh`, `nft`, `ip netns`, `ping`, `modprobe`, `ovpn-cli`, the UDP peer file, key material, and kernel fwmark/nft support.

## Integration Points
The test covers the optional `mark` argument in `ovpn-cli` `new_multi_peer` and the `SO_MARK` socket option path in the helper.

## Risks
Counter parsing is based on nft text output. The test uses only the first three peers and assumes all failed pings correspond exactly to nft counter increments. Existing nft rules are flushed in the test namespace.

## Test/Build Signals
The KTAP plan has six stages. Pass signals include baseline pings, nonzero nft drop counters matching lost packets, and successful recovery pings after flushing the ruleset.
