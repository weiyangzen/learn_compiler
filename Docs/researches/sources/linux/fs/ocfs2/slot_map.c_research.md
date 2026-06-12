# Research: sources/linux/fs/ocfs2/slot_map.c

## Purpose
`slot_map.c` manages OCFS2 node-to-slot assignments. A slot identifies a mounted node's per-slot resources, including journal and local system files. This file reads the on-disk slot map system file into memory, finds or clears slots for the local node, writes slot updates back to disk, and translates between cluster node numbers and OCFS2 slot numbers.

It supports both the old slot map format and the extended slot map format.

## Important APIs/Data Structures
- `struct ocfs2_slot`: in-memory slot entry with validity and node number.
- `struct ocfs2_slot_info`: flexible-array container holding format type, slots per block, slot map inode, mapped buffers, slot count, and in-memory slots.
- `ocfs2_init_slot_info()` / `ocfs2_free_slot_info()`: allocate, map, and free slot map state.
- `ocfs2_refresh_slot_info()`: rereads all mapped slot buffers and refreshes in-memory state.
- `ocfs2_find_slot()`: assigns a slot to the current node.
- `ocfs2_put_slot()`: clears the current node's slot and frees slot info.
- `ocfs2_clear_slot()`: clears an arbitrary slot.
- `ocfs2_node_num_to_slot()` and `ocfs2_slot_to_node_num_locked()`: translation helpers.

## Control Flow
Initialization allocates `struct ocfs2_slot_info` with room for `osb->max_slots`, records whether the extended slot map format is used, gets `SLOT_MAP_SYSTEM_INODE`, calculates the required physical size, maps each slot map block through the extent map, reads and validates the blocks, and stores the buffers.

Refreshing slot info rereads all mapped buffers with `OCFS2_BH_IGNORE_CACHE`, validates block numbers, and under `osb_lock` decodes either extended entries (`es_valid`, `es_node_num`) or old `__le16` entries where `OCFS2_INVALID_SLOT` means invalid.

Finding a slot first updates in-memory slot info under `osb_lock`. It prefers an existing slot for this node, otherwise tries the configured preferred slot and then the first free slot. It sets the in-memory slot, records `osb->slot_num`, releases the spinlock, and writes the corresponding slot buffer back. If the disk write fails, it invalidates the in-memory assignment and resets `osb->slot_num`.

Putting a slot refreshes state, invalidates the current slot under `osb_lock`, resets `osb->slot_num`, writes the cleared slot to disk, logs write errors, and frees all slot info. Clearing a slot follows the same invalidate-and-write pattern for a specified slot number.

## Dependencies
This file depends on OCFS2 system file lookup, extent mapping, inode cache I/O, heartbeat/node identity state in `ocfs2_super`, DLM glue, buffer-head I/O, and tracepoints. It uses on-disk slot map structures `struct ocfs2_slot_map`, `struct ocfs2_slot_map_extended`, and `struct ocfs2_extended_slot`.

## Integration Points
- Used during mount to initialize slot info and claim a slot for the local node.
- Used during dismount to clear the node's slot and release resources.
- Recovery and per-slot system-file paths use node/slot translation helpers.
- Works with the superblock lock `osb_lock`; some callers must already hold it for locked translation.

## Risks
- Disk write failure during slot claim can leave no assigned slot locally and must be handled by mount code.
- Old and extended formats update disk differently: old format rewrites all slots in one block, while extended format updates a single slot entry in the relevant block.
- `ocfs2_slot_to_node_num_locked()` requires `osb_lock`; callers that miss this locking requirement can race with refresh or slot clear.
- Slot map file size validation prevents under-sized files, but corrupted content is mostly interpreted as valid/invalid entries depending on format fields.

## Test/Build Signals
- Build coverage should verify flexible-array allocation, old and extended on-disk structure access, and prototypes in `slot_map.h`.
- Runtime validation includes block-number checks in `ocfs2_validate_slot_map_block()` and error logging for undersized slot map files or no free slots.
- Functional scenarios should cover old-format and extended-format mounts, preferred slot assignment, reuse of an existing node slot, no-free-slot failure, refresh after another node changes the map, clearing a slot, and write failure during slot claim.
