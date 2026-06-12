# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_priv.h

## Purpose
Provides private mlx5e TC flow structures and helper declarations shared by TC implementation files. It is the common contract for flow flags, parse attributes, encapsulation attachments, route attachments, rule offload helpers, slow-path handling, counters, and internal-port/meter access.

## Important APIs/Data Structures
`enum MLX5E_TC_FLOW_FLAG_*` extends exported TC flag bits with private state such as `OFFLOADED`, `HAIRPIN`, `SLOW`, `DUP`, `NOT_READY`, `DELETED`, `L3_TO_L2_DECAP`, `TUN_RX`, `FAILED`, `SAMPLE`, and `USE_ACT_STATS`.

`struct mlx5e_tc_flow_parse_attr` collects parse-time tunnel info, MPLS info, filter device, flow spec, pedit headers, modify-header actions, mirrored ifindexes, and action parser state. `struct mlx5e_tc_flow` is the central software flow object with rule handles, decap and encap lists, route references, hairpin/peer lists, slow/unready state, reference counting, completions, attributes, and chain mapping.

Inline flag helpers wrap bit operations with memory barriers. External declarations cover rule offload/unoffload, FDB offload, post actions, flow references, counters, namespace checks, slow-path transition, internal-port private state, and match-header accessors.

## Control Flow
Parser code fills `mlx5e_tc_flow_parse_attr`; action and tunnel code attach shared objects through the flow’s encap/decap/route arrays and lists. Offload paths install rule handles into `flow->rule[]` and mark flags. Neighbor and FIB update paths take flow references, wait for initialization or deletion completion, temporarily link flows through `tmp_list`, and transition flows between slow and fast paths.

## Dependencies
Depends on `en_tc.h` and TC action parsing helpers. Many declared functions are implemented outside this file, while the structures are consumed by CT, tunnel encapsulation, hairpin, meter, post-action, and representor code.

## Integration Points
`tc_tun_encap.c` uses the encap and route list fields heavily. `tc_ct.c` consumes flow attributes and namespace helpers. Xarrays, rhashtables, eswitch offloads, and flow counters are integrated indirectly through declarations here.

## Risks
`struct mlx5e_tc_flow` is shared mutable state across parser, offload, neighbor, FIB, and deletion paths; incorrect flag ordering or reference handling can lead to stale hardware rules or use-after-free. The helper comment for list-head arrays is important because `encap_flow_item` and `encap_route_flow_item` rely on container arithmetic through indexed arrays.

## Test/Build Signals
This is header-only, so build failures will surface as cross-module type or symbol mismatches. Runtime signals are indirect: TC offload, encap, decap, slow-path, peer-flow, and route-update tests should exercise the flags and list ownership modeled here.
