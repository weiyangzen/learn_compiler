# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.h

## Purpose
`bnxt_tc.h` defines the local data model and exported helpers for BNXT TC flower offload. It describes normalized flow keys, action state, tunnel caches, shared L2 nodes, and flow table nodes used by `bnxt_tc.c`, with stubs when flower offload is not compiled.

## Important APIs and Data Structures
- `struct bnxt_tc_l2_key`, `bnxt_tc_l3_key`, `bnxt_tc_l4_key`, and `bnxt_tc_tunnel_key` represent parsed match keys and masks.
- `struct bnxt_tc_actions` stores action flags and action payloads for forwarding, VXLAN forwarding, VLAN push/pop, tunnel encap/decap, L2 rewrite, and NAT translation.
- `struct bnxt_tc_flow` stores complete parsed match/action state plus accumulated/current stats and `stats_lock`.
- `struct bnxt_tc_tunnel_node` caches firmware tunnel handles by `ip_tunnel_key`; `struct bnxt_tc_l2_node` caches shared L2 keys; `struct bnxt_tc_flow_node` links TC cookies to firmware handles and reference nodes.
- Exported functions are `bnxt_tc_setup_flower()`, `bnxt_init_tc()`, `bnxt_shutdown_tc()`, `bnxt_tc_flow_stats_work()`, and `bnxt_tc_flower_enabled()`.

## Control Flow
- With `CONFIG_BNXT_FLOWER_OFFLOAD`, callers initialize TC state with `bnxt_init_tc()`, submit flower commands through `bnxt_tc_setup_flower()`, refresh counters with `bnxt_tc_flow_stats_work()`, and tear down with `bnxt_shutdown_tc()`.
- `bnxt_tc_flower_enabled()` checks `bp->tc_info && bp->tc_info->enabled`, allowing other files such as VF representor setup to reject TC callbacks when TC offload is unavailable.
- Without flower offload, all public functions are inline no-ops or return `-EOPNOTSUPP`, and `bnxt_tc_flower_enabled()` returns false.

## Dependencies
- The enabled branch includes `<net/ip_tunnels.h>` for `struct ip_tunnel_key`.
- It assumes BNXT core types, rhashtable types, RCU/list types, network address types, and `struct flow_cls_offload` are visible to the translation units including the header.
- Action and flow flags are consumed directly by `bnxt_tc.c` to choose HWRM fields and object lifetimes.

## Integration Points
- Included by `bnxt_tc.c` for implementation, by `bnxt_vfr.c` for representor TC setup, and by other BNXT paths that need to test TC flower availability.
- `struct bnxt_tc_flow_node` is the bridge between kernel TC cookie identity and firmware handles returned by CFA flow allocation.
- L2/tunnel cache structures are intentionally exposed in the header because they are part of the per-driver TC state shape.

## Risks
- The rhashtable key length `BNXT_TC_L2_KEY_LEN` hashes only the first 16 bytes of `struct bnxt_tc_l2_key`; this matches implementation assumptions and should not be changed casually.
- Action flags are bit positions consumed in multiple branches. Reusing or changing a bit would alter firmware programming behavior.
- The NAT substructure documents source and destination translation as mutually exclusive, but that invariant is enforced by parser behavior rather than the type system.
- Stub behavior must remain consistent with callers that expect no-op initialization and unsupported TC setup when the config is disabled.

## Test and Build Signals
- Build with and without `CONFIG_BNXT_FLOWER_OFFLOAD` to verify enabled definitions and inline stubs.
- TC compile coverage should include files that include this header without directly including tunnel headers.
- Runtime validation comes indirectly through flower add/delete/stats operations and VF-representor `ndo_setup_tc` paths.
