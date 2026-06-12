# Research: sources/linux/tools/testing/selftests/net/ovpn/test.sh

## Purpose
This is the full OpenVPN data-channel accelerator scenario. It validates topology setup, encrypted data traffic, LAN routing behind a peer, optional peer float, throughput, key rollover, peer/key queries, deletion while traffic is active, key cleanup, timeouts, and notification output.

## Important APIs/Data Structures
Local stage functions include `ovpn_prepare_network`, `ovpn_run_basic_traffic`, `ovpn_run_lan_traffic`, `ovpn_run_float_mode`, `ovpn_run_iperf`, `ovpn_run_key_rollover`, `ovpn_run_queries`, `ovpn_query_peer_missing`, `ovpn_run_peer_cleanup`, `ovpn_run_traffic_delete_peer`, `ovpn_run_key_cleanup`, `ovpn_run_timeouts`, and `ovpn_run_notifications`.

## Control Flow
After sourcing `common.sh`, the script sets traps and a KTAP plan of 12 or 13 stages depending on `OVPN_FLOAT`. It cleans old state, loads `ovpn`, configures all peers, runs traffic and lifecycle stages, then compares YNL notification captures against the selected JSON fixtures.

## Dependencies
It depends on `common.sh`, `ip`, `ping`, `tcpdump`, `iperf3`, `jq`, `diff`, `ovpn-cli`, `modprobe`, peer files, JSON fixtures, `data64.key`, and the kernel ovpn driver.

## Integration Points
Most small wrapper tests source this file after setting variables for cipher, protocol, MTU, float, or symmetric-ID mode. It is the main consumer of the JSON notification fixtures.

## Risks
The scenario is broad and timing-sensitive. Tcpdump capture windows, iperf startup, peer timeout sleeps, TCP-specific delete behavior, and notification normalization can all affect stability.

## Test/Build Signals
Pass signals are KTAP passes for every stage, successful tcpdump matches of OpenVPN data headers, iperf completion, expected failure for a missing peer query, and `Checking notifications ... OK` lines.
