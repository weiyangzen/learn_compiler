# Research: sources/linux/tools/testing/selftests/net/ovpn/udp_peers.txt

## Purpose
This data file defines the UDP peer table consumed by the OpenVPN selftests. It gives `ovpn-cli` deterministic peer IDs, TX IDs, transport addresses, ports, and tunnel addresses so multi-peer topologies are reproducible.

## Important APIs/Data Structures
The file is whitespace-delimited with 6 rows. The schema is `peer_id tx_id remote_addr remote_port local_addr local_port vpnaddr`. Representative entries: peer 1 tx 10 remote 10.10.1.1 vpn 5.5.5.2, peer 2 tx 11 remote 10.10.2.1 vpn 5.5.5.3, peer 3 tx 12 remote 10.10.3.1 vpn 5.5.5.4.

## Control Flow
`common.sh` counts this file to derive `OVPN_NUM_PEERS` when `OVPN_PROTO=UDP`. Server-side commands pass it to `ovpn-cli new_multi_peer` or `ovpn-cli listen`; client-side setup uses `awk` to extract the row matching each peer number.

## Dependencies
It depends on the interpretation hard-coded in `common.sh` and `ovpn-cli.c`. The addresses must match the veth and tunnel addressing created by `ovpn_setup_ns`.

## Integration Points
The file links the Bash topology, `ovpn-cli` peer registration, encrypted-data header expectations, and notification JSON fixtures.

## Risks
Changing row order, peer IDs, TX IDs, or addresses requires matching updates to tcpdump header checks and expected JSON. Malformed rows are silently skipped by fscanf/awk-style parsing paths.

## Test/Build Signals
Good signals are successful peer registration for every row, traffic between `5.5.5.*` tunnel addresses, and matching notification diffs.
