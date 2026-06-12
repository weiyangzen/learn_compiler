# Research: sources/linux/net/sched/act_tunnel_key.c

## Purpose
`act_tunnel_key.c` implements tc tunnel metadata manipulation. It can release existing tunnel destination metadata from an skb or attach transmit tunnel metadata for IPv4/IPv6 encapsulation with optional key ID, destination port, checksum/fragment flags, TOS, TTL, and Geneve/VXLAN/ERSPAN options.

## Important APIs/Data Structures
The action is registered as `act_tunnel_key_ops`, kind `tunnel_key`, ID `TCA_ID_TUNNEL_KEY`. Configuration is stored in RCU-managed `struct tcf_tunnel_key_params`, which holds the tunnel action, optional `metadata_dst`, and tc control action.

Important functions include `tunnel_key_act()`, `tunnel_key_copy_geneve_opt()`, `tunnel_key_copy_vxlan_opt()`, `tunnel_key_copy_erspan_opt()`, `tunnel_key_copy_opts()`, `tunnel_key_opts_set()`, `tunnel_key_init()`, `tunnel_key_dump()`, and `tcf_tunnel_key_offload_act_setup()`.

## Control Flow
Runtime action processing updates stats, reads parameters, and either drops the skb dst for release or replaces it with a clone of the configured metadata destination for set. Initialization parses the main parameter block, validates set versus release mode, builds tunnel flags and key ID, parses optional nested tunnel options to determine size, creates IPv4 or IPv6 metadata through tunnel helpers, initializes dst cache when enabled, copies options into the metadata, creates or replaces the tc action, validates control action, and RCU-swaps parameters.

Dump paths serialize the base action, tunnel addresses, key ID, destination port, checksum/no-frag flags, options, TOS, TTL, and timing metadata. Cleanup releases the metadata dst when the action is `SET`.

## Dependencies
The file depends on IP tunnel metadata helpers, Geneve/VXLAN/ERSPAN option formats, dst and dst-cache APIs, tc action core, netlink nested attribute validation, RCU, and flow action offload structures.

## Integration Points
Netlink configuration uses `TCA_TUNNEL_KEY_*` attributes and nested option attributes. Offload maps set to `FLOW_ACTION_TUNNEL_ENCAP` with a copied `ip_tunnel_info`, and release to `FLOW_ACTION_TUNNEL_DECAP`. The action participates in tc pernet registration and standard dump/cleanup hooks.

## Risks
Nested option validation is strict and type-specific: Geneve data must be at least four bytes and 4-byte aligned, VXLAN and ERSPAN allow only one option family, and total options cannot exceed `IP_TUNNEL_OPTS_MAX`. Metadata allocation paths must release dst resources on every failure. IPv4 and IPv6 source/destination must be provided as matched pairs. Compile-time `CONFIG_INET` and `CONFIG_DST_CACHE` change option and cache behavior. Runtime set clones metadata dst for each packet, so lifetime and dst reference handling are central.

## Test/Build Signals
Build signals include compilation with tunnel, Geneve, VXLAN, and ERSPAN headers. Runtime tests should cover release, IPv4 set, IPv6 set, key ID, no-checksum and no-frag flags, destination port, TOS/TTL, each option family, invalid mixed or duplicate options, missing address pairs, dump round-trips, metadata release on replacement and cleanup, and offload encap/decap setup.
