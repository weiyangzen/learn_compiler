# Research: sources/linux/drivers/net/ovpn/netlink-gen.c

## Purpose
This generated file defines the OpenVPN generic netlink family, command table, multicast groups, and attribute validation policies derived from `Documentation/netlink/specs/ovpn.yaml`.

## Important APIs/Data Structures
The exported object is `ovpn_nl_family`. Exported policy arrays include peer, peer-new, peer-set, peer-delete, keyconf, keyconf-get, keyconf-delete, keyconf-swap, and key-direction policies. `ovpn_nl_ops` maps commands such as `OVPN_CMD_PEER_NEW`, `OVPN_CMD_PEER_GET`, `OVPN_CMD_KEY_NEW`, and `OVPN_CMD_KEY_SWAP` to implementation callbacks declared in `netlink-gen.h`.

## Control Flow
Generic netlink dispatch validates attributes against the generated policies, invokes `ovpn_nl_pre_doit` for do commands, runs the command-specific peer/key handler, and then invokes `ovpn_nl_post_doit`. The peer-get command also has a dumpit variant with its own policy. The family is namespace-aware, supports parallel ops, and exposes a `peers` multicast group.

## Dependencies
The file depends on generic netlink, netlink policy helpers, UAPI OpenVPN attributes/commands, and implementation callbacks from the non-generated netlink code.

## Integration Points
`main.c` registers and unregisters the family through wrapper functions in netlink code. Userspace OpenVPN control tools send peer and key commands matching these policies. Kernel notification code uses the multicast group enum declared by the generated header.

## Risks
The file is generated and should stay synchronized with the YAML spec and UAPI header. Range policies encode protocol limits such as 24-bit peer ids and 3-bit key ids; changing UAPI without regenerating can reject valid userspace messages or accept invalid ones. `parallel_ops` means implementation callbacks must handle concurrency correctly.

## Test/Build Signals
Build should verify generated policies and callbacks match declarations. Runtime tests should send valid and invalid peer/key commands, dump peers by ifindex, validate range enforcement for peer/key ids, and subscribe to the peers multicast group.
