# Research: sources/linux/drivers/gpu/drm/xe/xe_sync_types.h

## Purpose
Defines the parsed synchronization entry structure shared by Xe sync parsing and execution code.

## Important APIs/Data Structures
`struct xe_sync_entry` stores syncobj references, input fence, timeline chain fences, user-fence syncobj and object, user address, timeline values, type, and flags.

## Control Flow
Parsing fills the relevant subset of fields depending on sync type and signal direction; signaling and cleanup later consume and release those fields.

## Dependencies
Uses Linux types and forward declarations for DRM syncobj, dma fences, fence chains, uAPI sync structure, and user fence.

## Integration Points
This is the per-sync element passed between ioctl parsing, scheduler dependency setup, output signaling, and cleanup.

## Risks
The structure contains several mutually exclusive ownership paths; cleanup must match the fields initialized by parse to prevent leaks or double releases.

## Test/Build Signals
Build coverage comes from sync implementation and ioctl users. Runtime tests should inspect parse failure cleanup for every partially initialized type.
