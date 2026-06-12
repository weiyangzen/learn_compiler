# Research: sources/linux/drivers/scsi/isci/remote_node_table.c

## Purpose
`remote_node_table.c` implements allocation and release of SCU remote node indexes. The SCU requires expander-attached STP devices to consume three consecutive remote-node entries, while SSP and direct SATA devices use one entry. This file maintains compact bitmaps that support both single-entry and triple-entry allocation.

## Important APIs and Data Structures
The public APIs are `sci_remote_node_table_initialize()`, `sci_remote_node_table_allocate_remote_node()`, and `sci_remote_node_table_release_remote_node_index()`. They operate on `struct sci_remote_node_table` from `remote_node_table.h`.

The table has two related bitmaps. `available_remote_nodes` records individual RNI availability, packed as three-bit groups inside four-bit nibbles. `remote_node_groups[3]` is a selector table that indexes groups with one, two, or three available entries. Helper functions set and clear individual node bits, whole groups, and group-selector bits.

## Control Flow
Initialization clears both bitmaps, computes the active array sizes from `remote_node_entries`, marks every individual remote node available, then populates group selector 2 for every complete group of three. If one or two entries remain, it populates selector 0 or 1 for the partial final group.

Single-node allocation searches selector 0 first, then selector 1, then selector 2. When it finds a group, it selects the first available bit within the group, clears the individual RNI bit, removes the group from its current selector, and moves it to the selector with one fewer available entries if applicable. Triple-node allocation searches selector 2 only, returns the first RNI in the group, clears selector 2, and clears the entire group from `available_remote_nodes`.

Single-node release computes the group index, asserts the group is not already full, moves the group selector according to the old group value, and sets the individual node bit. Triple-node release marks selector 2 and restores the entire three-entry group.

## Dependencies
This file includes `remote_node_table.h` and `remote_node_context.h`. It depends on constants `SCU_STP_REMOTE_NODE_COUNT`, `SCU_SSP_REMOTE_NODE_COUNT`, `SCIC_SDS_REMOTE_NODE_TABLE_*`, and `SCIC_SDS_REMOTE_NODE_CONTEXT_INVALID_INDEX`. It uses kernel `BUG_ON()` to catch impossible table indexes and double-free style conditions.

## Integration Points
Remote-device allocation uses this table to obtain an RNI before constructing an RNC. The returned index is stored in `struct sci_remote_node_context` and later used by request task contexts and remote-node context buffer posting. Releasing devices returns either one entry or a three-entry group depending on `sci_remote_device_node_count()` and device type.

## Risks
The table assumes a group size of three and packs each group into a nibble with valid bits `0x07`. Any change to hardware remote-node requirements must update all packing math together. The allocator has no locking of its own; callers must serialize access at a higher level. Release paths use `BUG_ON()` for full-group release mistakes, so corruption or double release can panic rather than fail gracefully. Partial final groups are supported, but off-by-one errors in `remote_node_entries` could expose invalid RNI values.

## Test and Build Signals
Build validation should compile the ISCI driver and catch constant/type mismatches. Unit-style validation can initialize small table sizes and check allocation/release for one-entry, two-entry, and three-entry remainders; repeated allocate/release cycles should never return `SCIC_SDS_REMOTE_NODE_CONTEXT_INVALID_INDEX` until capacity is exhausted. Runtime signals include successful discovery of mixed SSP/STP topologies and no `BUG_ON()` hits during device removal or rediscovery.
