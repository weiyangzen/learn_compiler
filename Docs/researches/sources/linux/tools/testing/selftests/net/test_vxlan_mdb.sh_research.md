# Research: sources/linux/tools/testing/selftests/net/test_vxlan_mdb.sh

## Purpose

`test_vxlan_mdb.sh` is a Linux networking selftest for VXLAN multicast database (MDB) support. It builds paired IPv4-underlay and IPv6-underlay namespace topologies, configures a bridge with VLAN-to-VNI mapping on a shared `external vnifilter` VXLAN device, and validates both control-plane MDB operations and data-plane multicast forwarding behavior for IPv4 and IPv6 overlay traffic.

## Important APIs/Data Structures

- Shell test lists: `CONTROL_PATH_TESTS`, `DATA_PATH_TESTS`, and `TESTS` drive selectable coverage.
- Shared helpers: `log_test`, `run_cmd`, and `tc_check_packets` provide command execution, result accounting, and packet counter checks through `tc -j -s` plus `jq`.
- Topology helpers: `setup_common_ns`, `setup_common`, `setup_v4`, `setup_v6`, and cleanup functions create namespaces, veth underlays, bridges, VLAN SVIs, VXLAN devices, VLAN tunnel mappings, and VNI filters.
- VXLAN/MDB APIs exercised through `bridge mdb add|replace|del|get|show|flush`, `bridge vni add`, `bridge vlan add|del`, `bridge fdb add`, and `ip link add ... type vxlan`.
- Data-path observability uses `tc clsact` and flower filters matching fields such as `enc_dst_ip`, `enc_key_id`, UDP `dst_port`, source/destination IP, and packet counts.

## Control Flow

The script parses options for specific tests, control-only/data-only subsets, pause behavior, and verbosity. It checks root privileges and required tools, verifies that `bridge mdb` supports `flush`, then repeatedly runs `setup; $test; cleanup` for every selected test.

Control-path tests cover basic add/replace/delete/get behavior for `(*, G)` and `(S, G)` MDB entries across IPv4/IPv6 overlay and underlay combinations. They verify default and replacement values for protocol, destination port, destination VNI, outgoing interface, filter mode, and source lists, plus expected failures for invalid protocols, invalid VNIs, VLAN-qualified MDB entries, missing remote destinations, duplicate entries, all-zero groups with unsupported attributes, and invalid source usage.

Data-path tests install MDB entries and send traffic with `mausezahn` from bridge VLAN interfaces. They validate encapsulation parameters, include/exclude source filtering, ingress replication, point-to-multipoint multicast underlay forwarding, egress VNI translation through a PVID/L3VNI path, catchall all-zero MDB entries, MDB/FDB precedence, and a 30-second torture case that mutates MDB entries while traffic is flowing.

## Dependencies

The file sources `lib.sh` for namespace and selftest helpers. Runtime dependencies include root privileges, `ip`, `bridge`, `tc`, `jq`, `mausezahn`, IPv4 and IPv6 namespace support, VXLAN external metadata support, bridge VLAN tunnel support, and a new enough iproute2 bridge command with VXLAN MDB flush support.

## Integration Points

This script integrates with the kselftest networking suite as a standalone executable. Its expected kernel integration points are bridge MDB netlink handling, VXLAN `external` and `vnifilter` devices, bridge VNI filtering, VLAN tunnel metadata, VXLAN multicast forwarding, FDB fallback, and tc flower counter reporting. The `-t`, `-c`, and `-d` options allow targeted execution from higher-level selftest runners.

## Risks

The test is environment-sensitive: missing `mausezahn` or stale iproute2 features cause skips or failures unrelated to kernel behavior. The long generated MDB dump test creates a large number of entries and can be slow or resource-heavy. Data-path checks rely on short sleeps and packet counters, so timing or delayed stats propagation can cause false failures. The torture test treats absence of a crash as success and may not detect subtle packet loss or ordering issues.

## Test/Build Signals

Success is reported through `Tests passed` and `Tests failed`, with process exit status `0` when `ret` remains clear. Skip paths use `ksft_skip` for missing privilege/tools/features. There is no build step for this shell script, but it depends on compiled external utilities and the kernel/iproute2 feature set matching the tested VXLAN MDB APIs.
