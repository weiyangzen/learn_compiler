# Research: sources/linux/net/openvswitch/flow_netlink.h

## Purpose
`flow_netlink.h` declares the Open vSwitch conversion layer between kernel flow structures and Open vSwitch generic-netlink attributes. It is the interface used by datapath flow commands, packet metadata extraction, action installation, action dumping, and NSH/tunnel helpers.

## Important APIs/Data Structures
The header exposes size estimators `ovs_tun_key_attr_size()` and `ovs_key_attr_size()`, match setup through `ovs_match_init()`, key parsing through `parse_flow_nlattrs()`, metadata parsing through `ovs_nla_get_flow_metadata()`, full match parsing through `ovs_nla_get_match()`, and key serialization through `ovs_nla_put_key()`, `ovs_nla_put_identifier()`, `ovs_nla_put_masked_key()`, and `ovs_nla_put_mask()`.

It also declares UFID helpers, tunnel-info serialization, flow action copy/add/dump/free helpers, and `nsh_hdr_from_nlattr()` for push-NSH action construction.

## Control Flow
Datapath control paths initialize a `sw_flow_match`, parse key and optional mask attributes with `ovs_nla_get_match()`, obtain a `sw_flow_id` through the UFID helpers, copy actions through `ovs_nla_copy_actions()`, and later serialize installed state through the `ovs_nla_put_*()` family. Packet receive from userspace uses only metadata parsing before packet header extraction.

## Dependencies
The header depends on kernel netlink, Open vSwitch UAPI, tunnel structures, and `flow.h`. It intentionally keeps implementation details in `flow_netlink.c` while exposing enough primitives for datapath and flow table code.

## Integration Points
`flow.c` uses `parse_flow_nlattrs()` and `ovs_nla_get_flow_metadata()` for userspace packet keys. `flow_table.c` frees installed actions through `ovs_nla_free_flow_actions()`. Datapath flow command code relies on match parsing, identifier parsing, action copying, and serialization.

## Risks
This header is a contract boundary: adding a new key or action without adding declarations here can leave datapath command code unable to validate, install, dump, or free it. The action free APIs are especially important because some installed actions own nested allocations such as tunnel metadata destinations or conntrack action state.

## Test/Build Signals
Build failures in datapath command code usually expose missing declarations or signature drift. Runtime signals include successful flow add/get/dump/delete operations with UFID and key identifiers, successful action installation and dump, and correct cleanup under RCU after flow replacement or deletion.
