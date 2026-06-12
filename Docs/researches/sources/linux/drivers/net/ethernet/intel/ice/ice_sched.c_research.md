# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sched.c

## Purpose
`ice_sched.c` implements the Intel ICE Tx scheduler software database and the AdminQ operations needed to mirror, extend, move, suspend, resume, rate-limit, and replay firmware scheduler topology. It owns port-level scheduler initialization, VSI and queue placement, aggregator node handling, and bandwidth/rate-limit profile programming.

## Important APIs/Data Structures
- Public entry points include `ice_sched_init_port`, `ice_sched_query_res_alloc`, `ice_sched_cleanup_all`, `ice_sched_cfg_vsi`, `ice_rm_vsi_lan_cfg`, `ice_rm_vsi_rdma_cfg`, `ice_cfg_agg`, `ice_move_vsi_to_agg`, queue/VSI bandwidth limit helpers, `ice_sched_replay_agg`, `ice_replay_vsi_agg`, and `ice_sched_replay_q_bw`.
- The core topology object is `struct ice_sched_node`, linked through `parent`, `children`, `sibling`, `tx_sched_layer`, `tc_num`, owner, VSI handle, aggregator ID, TEID, and cached AQ element data.
- `struct ice_port_info` supplies `root`, `sib_head`, `sched_lock`, RL profile lists, node ID xarray, and port state.
- `struct ice_hw` supplies scheduler layer counts, max child fanout, entry point layer, layer capability records, PSM clock frequency, burst size, aggregator list, and AdminQ access.
- Rate-limit state is represented by firmware `struct ice_aqc_rl_profile_elem`, local `struct ice_aqc_rl_profile_info`, and replayable `struct ice_bw_type_info` in VSI/queue contexts.
- Aggregator state is represented by `struct ice_sched_agg_info` and `struct ice_sched_agg_vsi_info`, including active TC bitmaps and replay bitmaps.

## Control Flow
- Initialization starts with `ice_sched_query_res_alloc`, which queries scheduler resource properties and caches layer fanout/capability information. `ice_sched_get_psm_clk_freq` reads the PSM clock source for rate-limit math. `ice_sched_init_port` queries default topology, creates the software root, inserts firmware default nodes, removes default non-root/non-TC nodes, initializes locks and profile lists, and marks the port ready.
- Topology mutation flows through AdminQ wrappers such as `ice_aq_add_sched_elems`, `ice_aq_delete_sched_elems`, `ice_aq_cfg_sched_elems`, `ice_aq_move_sched_elems`, and suspend/resume helpers. After successful firmware operations, local `ice_sched_node` trees and sibling heads are updated.
- VSI configuration enters via `ice_sched_cfg_vsi`: disabled TCs suspend existing VSI nodes; enabled TCs add a new VSI support path if needed, allocate LAN/RDMA queue contexts, grow child queue-group nodes, and resume suspended nodes.
- Removal enters through `ice_rm_vsi_lan_cfg` or `ice_rm_vsi_rdma_cfg`, which lock the scheduler, walk all TCs, reject removal if leaf queue nodes remain, delete owner-matching children, optionally delete empty VSI nodes, and clean aggregator VSI membership.
- Aggregator control creates/removes aggregator nodes per TC, moves VSIs under aggregator subtrees, moves them back to the default aggregator before deletion, and records replay bitmaps.
- Bandwidth control converts requested Kbps limits into firmware RL profiles, programs node CIR/EIR/SRL profile IDs, handles EIR/SRL mutual exclusion, maintains profile reference counts, and stores replayable queue/VSI bandwidth state.
- Replay routines rebuild aggregator nodes and VSI associations after reset, filter saved TC bitmaps against currently enabled TCs, and replay queue bandwidth from saved queue context state.

## Dependencies
- Includes `ice_sched.h` and indirectly depends on ICE common hardware, AdminQ, scheduler, VSI context, queue context, DCB, devlink, and firmware command definitions.
- Uses kernel primitives including `mutex`, `list_head`, `bitmap`, xarray allocation, device-managed allocation, endian helpers, field macros, and register IO helpers.
- Relies on firmware AdminQ command semantics for default topology, scheduler element add/delete/config/move/suspend/resume, scheduler resource query, and rate-limit profile add/remove.
- Uses helper APIs such as `ice_get_vsi_ctx`, `ice_is_vsi_valid`, `ice_is_tc_ena`, `ice_round_to_num`, `round_up_64bit`, `ice_sched_query_elem`, and debug/logging helpers.

## Integration Points
- VSI setup and teardown code calls `ice_sched_cfg_vsi`, `ice_rm_vsi_lan_cfg`, and `ice_rm_vsi_rdma_cfg` to attach or detach LAN/RDMA scheduler resources.
- Queue programming depends on `ice_sched_get_free_qparent` and queue context TEIDs maintained here.
- SR-IOV and netdev VF bandwidth operations ultimately depend on VSI bandwidth limit APIs exposed by this scheduler layer.
- Reset recovery uses `ice_sched_replay_agg_vsi_preinit`, `ice_sched_replay_agg`, `ice_replay_vsi_agg`, and `ice_sched_replay_q_bw` to restore topology and bandwidth state.
- Aggregator APIs integrate with devlink or higher-level resource controls that group VSIs under scheduler aggregators.

## Risks
- Scheduler tree mutations require `pi->sched_lock`; callers that bypass locking around lower-level helpers can corrupt parent/child/sibling state or race firmware updates.
- Several paths program firmware first and then update the software DB; partial failures can leave divergence if the local add/move/remove update fails after a successful AdminQ operation.
- `ice_sched_find_node_by_teid` assumes a valid non-NULL start node and bounded topology depth; invalid roots or corrupted children can crash recursion.
- Rate-limit profile reference counting and EIR/SRL exclusivity are subtle; stale references can leak profiles, while incorrect exclusivity handling can reject valid bandwidth changes or program invalid firmware state.
- Topology growth never shrinks extra queue nodes for lower queue counts, by design. This avoids disturbing rate-limited nodes but can surprise resource accounting.
- `ice_sched_move_nodes` checks `status && grps_movd != 1`; a successful status with unexpected moved count would not be converted to error, so firmware count validation depends on exact behavior.
- Device-managed allocations mixed with explicit `devm_kfree` and plain `kfree` require ownership consistency for node children, names, and profile objects.

## Test/Build Signals
- Build coverage should compile this file with the ICE driver and validate all AdminQ struct sizes, flexible-array uses, endian conversions, and symbol declarations against `ice_sched.h`.
- Runtime signals include successful port initialization, no scheduler debug errors during VSI create/delete, queue setup finding free parents, and correct reset replay of aggregators and bandwidth limits.
- Useful negative tests include insufficient parent fanout, invalid VSI handles, invalid bandwidth ranges, unsupported RL layers, EIR/SRL conflicts, and removal attempts while leaf queue nodes remain.
- Hardware or emulated firmware testing is important because most behavior depends on AdminQ responses, TEIDs, scheduler layer topology, and register-derived PSM clock values.
