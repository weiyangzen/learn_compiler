# Research: sources/linux/fs/afs/vl_alias.c

## Purpose
`vl_alias.c` detects when a newly discovered AFS cell is actually an alias of an existing cell. It uses YFS canonical cell names when available, otherwise compares root volumes or sampled volumes by ID, server UUIDs, and server endpoint address lists.

## Important APIs/Data Structures
- `afs_cell_detect_alias(struct afs_cell *cell, struct key *key)` is the public alias-detection entry point.
- `afs_sample_volume()` creates a temporary volume lookup context for a named volume.
- `afs_compare_volume_slists()` and `afs_compare_fs_alists()` compare volume/server/address topology.
- `yfs_check_canonical_cell_name()` asks YFS VL servers for the canonical cell name.
- `cell->alias_of` is set to the assumed canonical/master cell on success.

## Control Flow
Alias detection is serialized by `net->cells_alias_lock`. It first tries a YFS canonical-name query; if the returned name differs, it looks up that cell and marks the current cell as an alias. If YFS canonical naming is unsupported, it samples `root.cell` and compares it with root volumes of known cells. If there is no `root.cell`, it samples an arbitrary known volume from other non-root cells and checks whether the new cell contains a matching volume with matching server endpoints.

## Dependencies
The file depends on VL-server rotation, YFS VL client calls, volume creation/destruction, cell lookup/use, proc cell lists, volume rbtree/seqlock access, server lists, endpoint-state address lists, and RxRPC peer identity.

## Integration Points
`super.c` invokes `afs_cell_detect_alias()` during mount validation when `AFS_CELL_FL_CHECK_ALIAS` is set; if it returns 1, the mount context switches to `cell->alias_of` and reacquires a key. Cell creation/lookup code sets the alias-check flag.

## Risks
Alias detection is heuristic when YFS canonical names are unavailable. Comparing endpoint peer pointers assumes address lists are sorted/normalized consistently. Sampling arbitrary volumes can return transient errors or miss aliases if volumes do not overlap. The function transfers cell references into `alias_of`, so reference ownership must remain exact.

## Test/Build Signals
Runtime signals include the notice `Cell X is an alias of Y`, mount-context switching to the canonical cell, and correct behavior for YFS canonical-name servers. Test cases should cover explicit canonical aliases, shared `root.cell`, cells without `root.cell` but shared sampled volumes, non-overlapping cells, and interruptible alias-lock acquisition.
