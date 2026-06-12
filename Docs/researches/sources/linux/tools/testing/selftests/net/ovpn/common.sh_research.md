# Research: sources/linux/tools/testing/selftests/net/ovpn/common.sh

## Purpose
This shared Bash library implements the OpenVPN selftest harness: command wrappers, KTAP stage handling, namespace setup, interface and peer provisioning, capture-filter construction, notification capture, expected JSON comparison, and cleanup.

## Important APIs/Data Structures
Core functions include `ovpn_cmd_ok`, `ovpn_cmd_fail`, `ovpn_run_stage`, `ovpn_create_ns`, `ovpn_setup_ns`, `ovpn_add_peer`, `ovpn_build_capture_filter`, `ovpn_setup_listener`, `ovpn_compare_ntfs`, and `ovpn_cleanup`. Shared state includes `OVPN_PROTO`, `OVPN_ALG`, `OVPN_FLOAT`, `OVPN_SYMMETRIC_ID`, `OVPN_ID_OFFSET`, `OVPN_NUM_PEERS`, `OVPN_TMP_JSONS`, and `OVPN_LISTENER_PIDS`.

## Control Flow
Test scripts source this file, set environment knobs, then call its stage helpers. Setup creates `ovpn_peer*` namespaces, builds MP/P2P tun devices, links peers through veth pairs, registers peers and keys through `ovpn-cli`, optionally starts YNL listeners, and later compares listener JSON against variant-specific fixtures.

## Dependencies
It depends on Bash associative arrays, `ip netns`, `ovpn-cli`, the kernel `ovpn` generic netlink family, YNL `cli.py`, `jq`, `diff`, `tcpdump`, peer text files, JSON fixtures, `data64.key`, and `ktap_helpers.sh`.

## Integration Points
All OpenVPN shell tests source this file. It is the contract between small wrapper scripts, `ovpn-cli.c`, the JSON expected-notification files, and the kselftest KTAP output helpers.

## Risks
The harness assumes namespace creation, module support, and listener startup are reliable. It filters out IPv6 notifications before JSON diffing, so changes to YNL output shape or notification ordering can break comparisons. Background `ovpn-cli` processes are intentionally kept alive for sockets and must be cleaned up.

## Test/Build Signals
Positive signals are KTAP stage passes, successful `ovpn_cmd_ok` wrappers, tcpdump matches for encrypted data headers, and `Checking notifications ... OK` output from `ovpn_compare_ntfs`.
