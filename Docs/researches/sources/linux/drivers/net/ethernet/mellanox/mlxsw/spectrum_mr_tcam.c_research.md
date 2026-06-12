# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.c

## Purpose
This file implements the multicast router backend that programs routes through TCAM and flexible action blocks. It converts core MR route information into egress-RIF KVDL lists, counters, AFA actions, and generation-specific TCAM operations exposed through `mlxsw_sp->mr_tcam_ops`.

## Important APIs/Data Structures
- Exports `mlxsw_sp_mr_tcam_ops`, an `mlxsw_sp_mr_ops` backend.
- `struct mlxsw_sp_mr_tcam` stores private backend state from the lower-level TCAM ops.
- `struct mlxsw_sp_mr_erif_sublist` maps to one RIGR2 hardware entry containing eRIF indexes and optional next pointer.
- `struct mlxsw_sp_mr_tcam_erif_list` chains sublists and exposes the first KVDL index.
- `struct mlxsw_sp_mr_tcam_route` tracks eRIF list, AFA block, flow counter, action, route key, iRIF, min MTU, and lower-level route private storage.

## Control Flow
Route creation initializes the route snapshot, populates the eRIF list from core route info, allocates a flow counter, builds and commits an AFA block, allocates lower-level route private data, and calls lower-level `route_create()`. The AFA block always counts packets and then either traps, forwards through multicast router action, or forwards plus traps.

eRIF lists allocate KVDL entries as needed, pack RIGR2 records, and link records through next pointers. Commit skips already synced sublists. Deletion of an eRIF builds a fresh list without that RIF, creates a fresh AFA block pointing at it, updates the TCAM entry, and then destroys the old block/list.

Action, MTU, and full route updates rebuild an AFA block and update the TCAM entry before replacing the old block. iRIF updates are only allowed while the route action is trap, because forwarding actions bake iRIF into the AFA block.

## Dependencies
The file depends on the MR core contract, KVDL allocation, flow counters, AFA block helpers, RIGR2 register packing, and lower-level `mlxsw_sp_mr_tcam_ops` selected by the main driver.

## Integration Points
- `spectrum_mr.c` calls this backend through `mlxsw_sp_mr_ops`.
- KVDL manager supplies RIGR2 entries for multicast eRIF lists.
- Flow counter manager provides per-route counters used by MR stats updates.
- AFA is the action encoding layer for trap, trap-and-forward, and multicast router forwarding.

## Risks
- Hardware updates are done by constructing new resources first and swapping after TCAM update; error paths must free the new resources without disturbing the old route.
- Empty or trap-only routes may have eRIF lists that are not yet committed; forwarding actions require commit before AFA block commit.
- `mlxsw_sp_mr_erif_list_move()` uses `list_splice()` without reinitializing the source list; callers immediately discard/stop using the source.
- `route_irif_update()` returning `-EINVAL` for non-trap routes is intentional and protects against stale AFA blocks.
- Resource leaks can span KVDL sublists, flow counters, AFA blocks, and lower-level route private allocations.

## Test/Build Signals
- Tests should inject failures at KVDL allocation, counter allocation, AFA append/commit, and TCAM update.
- Functional multicast tests should cover eRIF list growth across multiple RIGR2 entries, eRIF deletion, action transitions, MTU updates, iRIF resolution, stats reads, and route destroy.
