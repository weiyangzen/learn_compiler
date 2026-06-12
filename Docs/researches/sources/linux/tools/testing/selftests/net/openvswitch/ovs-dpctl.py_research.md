# Research: sources/linux/tools/testing/selftests/net/openvswitch/ovs-dpctl.py

## Purpose
This Python utility is a lightweight userspace controller for the kernel Open vSwitch generic netlink APIs. It creates/deletes datapaths, attaches vports, parses dpctl-style flow keys and actions, dumps flows, listens for packet upcalls, and prints psample events for the shell selftests.

## Important APIs/Data Structures
Key classes are `ovs_dp_msg`, `ovsactions`, `ovskey`, `OvsPacket`, `OvsDatapath`, `OvsVport`, `OvsFlow`, `psample_sample`, and `PsampleEvent`. Parser helpers such as `parse_attrs`, `parse_extract_field`, `parse_flags`, `convert_ipv4`, and `convert_ipv6` translate textual flow/action syntax into pyroute2 NLA objects.

## Control Flow
`main()` registers custom netlink atoms, validates pyroute2 version, builds argparse subcommands, opens OVS generic netlink sockets, then dispatches to `show`, `add-dp`, `del-dp`, `add-if`, `del-if`, `dump-flows`, `add-flow`, `del-flows`, or `psample-events`. Flow creation parses key and action strings into `OvsFlow.ovs_flow_msg` before sending `OVS_FLOW_CMD_NEW`.

## Dependencies
It depends on Python 3, pyroute2 >= 0.6, generic netlink families `ovs_datapath`, `ovs_vport`, `ovs_flow`, `ovs_packet`, and `psample`, plus `pyroute2.iproute` for LWT tunnel link creation when requested.

## Integration Points
The shell OVS tests call this file for all datapath lifecycle and flow operations. The utility also exposes long-running upcall and psample listeners whose stdout is grepped by `openvswitch.sh`.

## Risks
The custom parser only supports the subset of dpctl syntax encoded here; unsupported or malformed nested actions fail before reaching the kernel. Default object arguments instantiate sockets at import time, so dependency or netlink-family failures can surface early. Tunnel behavior differs depending on `--lwt` and kernel support.

## Test/Build Signals
Useful signals are successful subcommand exit status, printed datapath/vport/flow summaries, `listening on upcall packet handler`, `MISS upcall`, `userspace action command`, and `listening for psample events` lines. Import failure prints a pyroute2 install/upgrade hint.
