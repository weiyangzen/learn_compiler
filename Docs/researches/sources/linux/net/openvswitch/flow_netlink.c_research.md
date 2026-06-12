# Research: sources/linux/net/openvswitch/flow_netlink.c

## Purpose
`flow_netlink.c` translates Open vSwitch flow keys, masks, tunnel metadata, NSH fields, UFIDs, and actions between kernel structures and netlink attributes. It is the main userspace ABI validation and serialization layer for flow operations and action installation.

## Important APIs/Data Structures
- `struct ovs_len_tbl` and the `ovs_*_lens` tables define expected attribute lengths for keys, tunnel options, VXLAN extensions, and NSH attributes.
- `update_range()` and `SW_FLOW_KEY_*` macros write key/mask fields while tracking significant byte ranges.
- `match_validate()` verifies that parsed key and mask attributes are consistent with EtherType, IP protocol, fragment state, and ND/conntrack overlap rules.
- Tunnel parsers include `ip_tun_from_nlattr()`, `genev_tun_opt_from_nlattr()`, `vxlan_tun_opt_from_nlattr()`, and `erspan_tun_opt_from_nlattr()`.
- Key parsers include `parse_flow_nlattrs()`, VLAN parsing helpers, `metadata_from_nlattrs()`, `ovs_key_from_nlattrs()`, `ovs_nla_get_match()`, and `ovs_nla_get_flow_metadata()`.
- Key serializers include `ovs_nla_put_key()`, `ovs_nla_put_identifier()`, `ovs_nla_put_masked_key()`, `ovs_nla_put_mask()`, and tunnel/NSH emitters.
- Action APIs include `ovs_nla_copy_actions()`, `ovs_nla_add_action()`, `ovs_nla_put_actions()`, and RCU/non-RCU action frees.
- Specialized action validation covers userspace, output, truncate, hash, VLAN/MPLS/NSH push-pop, set/set-masked, sample, clone, check-packet-length, dec-ttl, conntrack, meter, drop, and psample.

## Control Flow
Flow install parsing starts by indexing key attributes, peeling VLAN encap attributes, parsing metadata and protocol fields into `sw_flow_match`, then parsing or synthesizing masks and validating attribute combinations. Actions are copied into `sw_flow_actions` after recursive validation, with nested sample/clone/check-packet-length/dec-ttl actions bounded by `OVS_COPY_ACTIONS_MAX_DEPTH`. Dump paths serialize keys, masks, identifiers, tunnel metadata, and stored actions back into userspace netlink format.

## Dependencies
The file depends on kernel netlink, Open vSwitch UAPI, tunnel, Geneve, VXLAN, ERSPAN, MPLS, NSH, IPv4/IPv6, and local `drop.h`, `flow.h`, `datapath.h`, and `flow_netlink.h`. It also calls conntrack helpers such as `ovs_ct_verify()`, `ovs_ct_copy_action()`, `ovs_ct_put_key()`, and `ovs_ct_action_to_attr()` through local includes.

## Integration Points
`flow.c` uses `parse_flow_nlattrs()` and `ovs_nla_get_flow_metadata()` for userspace packet key extraction. Flow command handling outside this subset uses `ovs_nla_get_match()`, identifier helpers, and action-copy helpers before inserting flows into `flow_table.c`. Action execution consumes the validated and transformed action stream.

## Risks
This file guards a large ABI surface; permissive validation can corrupt keys or allow invalid packet mutations, while strict validation can reject userspace flows. The source copy in this repository shows duplicated/garbled lines around IPv6 validation, `ovs_nla_put_tunnel_info()`, and action allocation/free sections; those are build-risk signals unless they are artifacts intentionally handled elsewhere. Tunnel option length and mask handling are especially sensitive because options are variable-length but stored at the end of `sw_flow_key::tun_opts`.

## Test/Build Signals
Build signals include `BUILD_BUG_ON(OVS_KEY_ATTR_MAX != 32)` and `BUILD_BUG_ON(OVS_ACTION_ATTR_MAX != 25)`, plus compiler diagnostics for duplicated or malformed source. Runtime tests should cover netlink round trips for all key families, masks with exact and wildcard fields, VLAN nesting, tunnel metadata variants, NSH push/pop, UFID and key identifiers, action recursion depth, conversion of set to set-masked actions, and rejection of invalid action sequences.
