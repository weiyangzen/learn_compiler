# Research: sources/linux/fs/ocfs2/slot_map.h

## Purpose
`slot_map.h` declares the OCFS2 slot map interface. Slot map users call these functions to initialize slot state, claim or release the local node's slot, refresh slot data, translate node numbers to slots, translate slots to node numbers, and clear a slot.

## Important APIs/Data Structures
- `ocfs2_init_slot_info(struct ocfs2_super *osb)`: initializes in-memory slot map state from the slot map system inode.
- `ocfs2_free_slot_info(struct ocfs2_super *osb)`: releases slot info buffers and inode references.
- `ocfs2_find_slot(struct ocfs2_super *osb)`: claims a slot for the current node and writes the assignment to disk.
- `ocfs2_put_slot(struct ocfs2_super *osb)`: clears the current node's slot and frees slot info.
- `ocfs2_refresh_slot_info(struct ocfs2_super *osb)`: rereads slot map buffers from disk.
- `ocfs2_node_num_to_slot(struct ocfs2_super *osb, unsigned int node_num)`: finds a slot by cluster node number.
- `ocfs2_slot_to_node_num_locked(struct ocfs2_super *osb, int slot_num, unsigned int *node_num)`: returns the node number for a slot while caller holds `osb_lock`.
- `ocfs2_clear_slot(struct ocfs2_super *osb, int slot_num)`: invalidates a slot and writes the change.

## Control Flow
The header itself has no implementation. Typical lifecycle is initialize slot info, refresh or claim a slot during mount, use translation helpers during cluster operation and recovery, then put the slot during dismount.

## Dependencies
The header depends on `struct ocfs2_super` being declared by including code. All storage structures are private to `slot_map.c`, so callers interact only through function calls.

## Integration Points
- Mount and dismount code use the lifecycle functions.
- Recovery code can translate slots to node numbers and clear stale slot ownership.
- Other OCFS2 subsystems use node-to-slot mappings to locate per-slot system files.

## Risks
- The locked translation helper depends on caller-held `osb_lock`, but the C type system cannot enforce it.
- The API exposes slot clearing by number, so callers must avoid clearing active slots owned by healthy nodes.

## Test/Build Signals
- Build failures here indicate slot map signature drift.
- Integration tests should verify lifecycle ordering, lookup behavior under `osb_lock`, and cleanup on mount failure paths.
