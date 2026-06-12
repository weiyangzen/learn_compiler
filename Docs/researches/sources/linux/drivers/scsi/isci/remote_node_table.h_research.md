# Research: sources/linux/drivers/scsi/isci/remote_node_table.h

## Purpose
`remote_node_table.h` defines the allocator data structure and packing constants for SCU remote node indexes. It exposes the small API used by the rest of the driver to initialize a pool, allocate one or three remote-node entries, and release them.

## Important APIs and Data Structures
`struct sci_remote_node_table` contains `available_nodes_array_size`, `group_array_size`, `available_remote_nodes`, and `remote_node_groups`. The available-node bitmap packs two three-node sets per byte and therefore eight sets per `u32`. `remote_node_groups` provides three selector arrays for groups with one, two, or three free entries.

Key constants include `SCU_STP_REMOTE_NODE_COUNT` for three-entry STP allocations, `SCU_SSP_REMOTE_NODE_COUNT` and `SCU_SATA_REMOTE_NODE_COUNT` for single-entry allocations, `SCIC_SDS_REMOTE_NODE_TABLE_FULL_SLOT_VALUE` (`0x07`) for a full three-entry group, and `SCIC_SDS_REMOTE_NODE_TABLE_INVALID_INDEX` for selector lookup failure.

Public functions are `sci_remote_node_table_initialize()`, `sci_remote_node_table_allocate_remote_node()`, and `sci_remote_node_table_release_remote_node_index()`.

## Control Flow
The header does not implement control flow, but it defines the allocator contract: initialize with controller-reported remote-node capacity, allocate by requested node count, then release by the same node count and base index. The requested node count is expected to match the hardware requirement of the device being represented.

## Dependencies
The header includes `isci.h` for `u16`, `u32`, and `SCI_MAX_REMOTE_DEVICES`. Array dimensions are compile-time expressions derived from `SCI_MAX_REMOTE_DEVICES` and the SCU group constants, so the table has fixed maximum storage but runtime active sizes.

## Integration Points
The allocator feeds `struct sci_remote_node_context.remote_node_index`, which in turn feeds SCU remote-node context posting and task-context construction. Device setup code chooses the remote-node count based on whether the device is SSP/direct SATA or expander-attached STP.

## Risks
The data structure is specialized for a three-entry STP requirement. If the hardware or topology rules change, the constants, comments, selector dimensions, and implementation math must be changed together. The API does not encode ownership, locking, or node-count validation beyond implementation checks, so callers must release with the same count they allocated.

## Test and Build Signals
Build validation should check array bounds and include dependencies for all users. Behavioral tests should verify capacity calculations for `SCI_MAX_REMOTE_DEVICES` values that are and are not multiples of `SCU_STP_REMOTE_NODE_COUNT`. Runtime signals are stable RNI assignment under repeated device discovery/removal and absence of invalid RNI failures when capacity is available.
