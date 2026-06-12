# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vf_ccs_types.h

## Purpose
Defines VF CCS migration context identifiers and per-device CCS state.

## Important APIs/Data Structures
`enum xe_sriov_vf_ccs_rw_ctxs` names read/save and write/restore contexts. `for_each_ccs_rw_ctx()` iterates both contexts. `struct xe_sriov_vf_ccs_ctx` stores context id, migration exec queue, and CCS batch-buffer mem pool. `struct xe_sriov_vf_ccs` stores both contexts and an initialized flag.

## Control Flow
Initialization fills both context slots, registers them with GuC, then sets `initialized`. Later attach/detach, rebase, and print paths iterate the contexts using the macro.

## Dependencies
Uses Linux types and forward-referenced Xe exec queue and memory-pool structures.

## Integration Points
Embedded in `struct xe_device_vf` and consumed by VF CCS implementation and readiness helpers.

## Risks
The enum order maps directly to read/write behavior and BO `bb_ccs` indexing; changing it requires auditing all users.

## Test/Build Signals
Build checks ensure the enum count sizes arrays correctly. Runtime signals include both save and restore contexts being initialized and printed.
