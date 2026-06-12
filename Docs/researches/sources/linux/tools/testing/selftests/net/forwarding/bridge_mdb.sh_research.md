# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_mdb.sh

## Purpose
This selftest validates Linux bridge multicast database (MDB) behavior for IPv4, IPv6, and L2 multicast entries on a VLAN-filtering bridge. It covers configuration semantics, large dumps, flush filtering, host and port forwarding behavior, IGMPv3/MLDv2 control packet processing, and what survives when multicast snooping is disabled.

## Important APIs and Data Structures
The script is organized around `ALL_TESTS` entries `cfg_test`, `fwd_test`, `ctrl_test`, and `disable_test`. Topology helpers create `h1`, `h2`, VLAN subinterfaces, `br0`, bridge VLANs 10 and 20, and `clsact` qdiscs. The main kernel/user APIs are `bridge mdb add|replace|del|get|show|flush`, `bridge vlan`, `ip link`, `tc flower`, `jq`, and packet generation through `$MZ`.

## Control Flow
`setup_prepare` maps `NETIFS`, prepares VRFs, enables forwarding, builds host VLANs, and creates `br0` with multicast snooping and IGMPv3/MLDv2. `cfg_test` validates host/port CLI rules, source-list rules, large-scale dump behavior, and flush selectors. `fwd_test` enables a querier, installs MDB entries, sends multicast traffic, and checks local or port delivery. `ctrl_test` injects IGMP/MLD reports and checks whether temporary entries learn new sources while permanent entries remain stable. `disable_test` compares permanent and temporary entry retention across snooping disable.

## Dependencies
It sources `lib.sh` and `tc_common.sh`. It requires bridge MDB flush support in iproute2, VLAN support, VRFs, mausezahn, `tc`, `jq`, and kernel multicast snooping support.

## Integration Points
The file exercises bridge netlink MDB UAPI, multicast snooping state machines, VLAN-aware bridge forwarding, and traffic-control statistics used by other forwarding selftests.

## Risks
The tests are timing-sensitive around querier startup and MDB aging. Large dummy bridge creation stresses system resources. Failures can come from old iproute2, missing packet generator features, or drivers that handle learned entries differently from software bridge state.

## Test/Build Signals
The script skips if `bridge mdb help` lacks `flush`. Passing signals that bridge MDB configuration, flush, forwarding, and control-packet behavior match expected kernel and iproute2 semantics.
