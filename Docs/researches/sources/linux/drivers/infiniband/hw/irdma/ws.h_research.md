# Research: sources/linux/drivers/infiniband/hw/irdma/ws.h

## Purpose
This header defines the IRDMA work scheduler node model and exposes the small public API used by the rest of the IRDMA driver to add, remove, and reset scheduler resources.

## Important APIs/data structures
- `enum irdma_ws_node_type` distinguishes parent nodes from leaf nodes.
- `enum irdma_ws_match_type` identifies lookup by VSI index or traffic class.
- `struct irdma_ws_node` stores sibling and child list links, parent pointer, LAN queue-set handle, scheduler IDs, RDMA QS handle, VSI index, traffic class, user priority, relative bandwidth, priority type, and leaf/enable flags.
- Public functions are `irdma_ws_add()`, `irdma_ws_remove()`, and `irdma_ws_reset()`.

## Control flow
The header has no runtime control flow. It fixes the structure layout consumed by `ws.c` and lets other IRDMA translation units request scheduler-tree changes for a `struct irdma_sc_vsi`.

## Dependencies
It includes `osdep.h` for kernel/list types and forward-declares `struct irdma_sc_vsi`. The implementation depends on the rest of IRDMA for CQP commands and QoS state, but this header keeps those dependencies out of the interface.

## Integration points
`struct irdma_ws_node` instances are allocated in `ws.c`, linked into the device WS tree, and passed to LAN-side qset callbacks. The public functions are the integration surface for QP/QoS code that needs a valid scheduler handle.

## Risks
The structure mixes hardware-facing fields (`index`, `qs_handle`, `l2_sched_node_id`) with software list ownership and LAN handles. Future changes must preserve initialization and cleanup symmetry because partially initialized nodes are visible to both firmware commands and LAN callbacks.

## Test/build signals
Successful IRDMA builds validate that `ws.c` and callers agree on this interface. Runtime validation comes from scheduler add/remove paths using the structure without list corruption, stale handles, or invalid node IDs.
