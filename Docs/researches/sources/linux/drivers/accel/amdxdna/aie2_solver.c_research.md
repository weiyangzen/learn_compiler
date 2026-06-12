# Research: sources/linux/drivers/accel/amdxdna/aie2_solver.c

## Purpose
- Provides the in-driver resource solver that assigns AIE column partitions and a default DPM level to active workloads based on requested columns and QoS information.

## Important APIs/Data Structures
- Public entry points: `xrsm_init()`, `xrs_allocate_resource()`, `xrs_release_resource()`.
- Internal state: `struct solver_state`, `struct solver_rgroup`, `struct solver_node`, `struct partition_node`.
- Key helpers: `sanity_check()`, `set_dpm_level()`, `allocate_partition()`, `get_free_partition()`, `remove_solver_node()`.

## Control Flow
- `xrsm_init()` copies the initialization config and initializes the resource-group lists and bitmap.
- `xrs_allocate_resource()` validates the request, rejects duplicate request IDs, allocates a solver node, finds or shares a partition, calls the backend `load` action, computes a DPM level that satisfies the new request and all existing nodes, then records callback state.
- `allocate_partition()` first tries to find a free contiguous column range from the request’s allowed start columns; if none exists, it searches for a shareable existing partition with matching size and start position.
- `xrs_release_resource()` finds the node by request ID, invokes the backend `unload` callback, then decrements or frees the partition bookkeeping.

## Dependencies
- Depends on the abstractions defined in `aie2_solver.h`, especially `struct init_config` and `struct xrs_action_ops`.
- Uses Linux bitmaps and DRM logging but does not touch firmware directly.

## Integration Points
- AIE2 hardware startup in `aie2_pci.c` creates the solver with per-device clock tables and load or unload callbacks that create or destroy firmware contexts.
- The PM layer is indirectly integrated through the `set_dft_dpm_level` action.

## Risks
- The allocator is greedy and local; it does not rebalance existing assignments, so fragmentation or stale sharing policy can reject feasible future requests.
- DPM recalculation only raises the default level to the max of active sessions; if policy requirements change, release paths may need explicit downshift logic elsewhere.

## Test/Build Signals
- Build signals: clean compilation against bitmap helpers and the solver header.
- Runtime signals: successful hardware-context allocation with stable start-column assignments, plus DPM defaults that rise with stricter QoS requests.
