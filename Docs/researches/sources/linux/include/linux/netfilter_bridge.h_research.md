# Research: sources/linux/include/linux/netfilter_bridge.h

## Purpose
Provides bridge netfilter helpers for tracking physical ingress/egress bridge devices, fake route cleanup, and bridge-specific skb extension access.

## Important APIs/Data Structures
`nf_bridge_frag_data` stores MAC and VLAN information used during bridge fragmentation. When bridge netfilter is enabled, helpers expose `br_handle_frame_finish()`, `br_drop_fake_rtable()`, `nf_bridge_info_get()`, `nf_bridge_info_exists()`, physical ifindex/device accessors, and `nf_bridge_in_prerouting()`. Disabled builds provide no-op or false stubs.

## Control Flow
Bridge packet paths attach bridge netfilter metadata to skb extensions. Netfilter and bridge code query that metadata to decide physical device context, drop fake route dst entries, and detect prerouting state.

## Dependencies
Includes UAPI bridge netfilter definitions and `sk_buff` support; enabled code uses skb extensions, dst entries, net devices, and RCU device lookup.

## Integration Points
Integrates bridge forwarding with IPv4/IPv6/ARP netfilter paths that need original physical bridge port information.

## Risks
Helpers return zero/NULL when bridge metadata is absent, so callers must handle non-bridged packets. Physical output device pointers are stored in skb metadata and must obey lifetime/RCU expectations.

## Test/Build Signals
Builds differently with and without `CONFIG_BRIDGE_NETFILTER`. Tests should cover bridged prerouting, VLAN fragment metadata, fake route dropping, and disabled-config stub behavior.
