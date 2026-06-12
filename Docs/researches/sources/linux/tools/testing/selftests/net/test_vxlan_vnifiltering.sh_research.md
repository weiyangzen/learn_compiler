# Research: sources/linux/tools/testing/selftests/net/test_vxlan_vnifiltering.sh

## Purpose

`test_vxlan_vnifiltering.sh` validates the VXLAN VNI filtering API and datapath. It creates simulated hypervisors and VM namespaces with overlapping VLANs, uses collect-metadata VXLAN devices with `vnifilter`, and verifies that only configured VNIs are accepted while per-VNI remote or multicast configuration forwards traffic correctly.

## Important APIs/Data Structures

- `TESTS` includes API validation, unicast datapath, per-VNI remote datapath, multicast-group datapath, per-VNI multicast-group datapath, and a mixed traditional/metadata/vnifilter scenario.
- `setup-hv-networking` configures underlay IPv4 and IPv6 addresses on hypervisor veth devices.
- `setup-vm` is the core topology generator. Its comma-separated `VATTRS` map VLAN ID, address family, local IP, remote/group address, VXLAN type (`default`, `metadata`, `vnifilter`, `vnifilterg`), and destination port into VM VLAN interfaces, bridge VLAN entries, VXLAN devices, tunnel IDs, VNI filters, and optional per-VNI group/remote state.
- VXLAN APIs include `ip link add ... type vxlan external vnifilter`, traditional `id`-based VXLAN devices, `bridge vni add`, `bridge vlan ... tunnel_info id`, `bridge fdb add ... src_vni`, and per-VNI `group` or `remote`.

## Control Flow

After parsing options and checking root/tool/iproute2 support, each selected test function creates a clean topology and calls cleanup afterward. `vxlan_vnifilter_api` first verifies command semantics: a `vnifilter` VXLAN device requires `external`, VNI IDs can be added and updated, duplicate VNI use across devices is rejected, per-VNI multicast groups can be set, and the vnifilter flag cannot be toggled on an existing device.

The datapath tests build two hypervisor namespaces connected by an underlay veth pair, then create four VM namespaces across two bridge domains. They use pings from VM 11 to VM 12 and VM 21 to VM 22 to validate IPv4 and IPv6 underlay default remotes, per-VNI remotes, device-level multicast groups, and per-VNI multicast groups. The mixed test adds traditional VXLAN and metadata non-filtering VXLAN devices on separate destination ports and verifies those continue to work alongside VNI-filtering devices.

## Dependencies

The script sources `lib.sh` for namespace and wait helpers. It requires root privileges, `ip`, `bridge`, `ping` or `ping6`, VXLAN external metadata support, bridge VNI command support, VLAN filtering support, and IPv4/IPv6 namespace networking.

## Integration Points

This file exercises the iproute2-to-kernel netlink contract for VXLAN VNI filtering and bridge tunnel metadata. It integrates VXLAN device creation, bridge VLAN/VNI state, VM VLAN interfaces, IPv4 and IPv6 underlay routing, multicast group membership, and ordinary ping datapath checks.

## Risks

The `setup-vm` parser is compact and highly parameterized; small changes to the `VATTRS` format can silently alter the generated topology. Some `check_hv_connectivity` calls pass variable names without shell expansion in the source, so behavior depends on how `ping` treats those strings if reached as written. The script validates reachability with ping, not packet counters, so it may not expose duplicate delivery or forwarding-path selection issues.

## Test/Build Signals

Pass/fail is reported through `log_test`, with totals printed at the end. API checks expect exact command return codes, while datapath checks expect successful VM pings. Skip paths cover missing root, missing `ip`, missing `vnifilter` support in `ip link help vxlan`, and missing `bridge vni` support. No build step is needed.
