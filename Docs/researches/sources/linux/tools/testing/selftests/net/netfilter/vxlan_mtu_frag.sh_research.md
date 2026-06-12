# Research: sources/linux/tools/testing/selftests/net/netfilter/vxlan_mtu_frag.sh

## Purpose
This shell selftest checks that large packets traversing a VXLAN bridge with `br_netfilter` do not trigger kernel panics or crashes when fragmentation is involved. Packet delivery is not expected; absence of panic is the pass condition.

## Important APIs/Data Structures
The topology has namespaces `host`, `vtep`, and `router`. `vtep` owns bridge `br0`, VXLAN device `vxd` with external VNI filtering, VLAN filtering, VLAN-to-VNI tunnel mappings for VLANs 10 and 20, and veth links to host and router.

## Control Flow
The script verifies `br_netfilter` availability, creates the topology, configures host untagged and VLAN interfaces, configures the bridge/VXLAN tunnel endpoint, and brings router-facing links up. Test functions set a small VXLAN MTU, add static neighbors on the host, and send oversized pings over untagged and tagged paths. `do_test()` runs both traffic classes and always treats dropped frames as acceptable.

## Dependencies
It sources `lib.sh` and requires `modprobe`, `ip`, `bridge`, `ping`, network namespaces, veth, VLAN, bridge VLAN filtering, VXLAN external mode, VNI filtering, and `br_netfilter`.

## Integration Points
The test targets bridge netfilter interaction with VXLAN encapsulation, VLAN tunnel metadata, and fragmentation handling. It fits the netfilter selftest suite but primarily detects kernel stability regressions.

## Risks
Because the expected network outcome is packet loss, the script will not catch semantic forwarding failures. Its value is in panic detection; automated runners must inspect kernel logs separately if a crash does not terminate the test cleanly.

## Test/Build Signals
Success prints `Test for VxLAN fragmentation with large MTU in br_netfilter:` followed by `PASS!`. Missing `br_netfilter` support exits with kselftest skip.
