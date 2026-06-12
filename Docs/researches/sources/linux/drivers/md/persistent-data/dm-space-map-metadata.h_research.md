# Research: sources/linux/drivers/md/persistent-data/dm-space-map-metadata.h

## Purpose
This header declares the metadata-space-map interface and size limits. Metadata space maps manage the blocks that hold persistent metadata itself.

## Important APIs/data structures
`DM_SM_METADATA_BLOCK_SIZE` expresses the fixed metadata block size in sectors. `DM_SM_METADATA_MAX_BLOCKS` and `DM_SM_METADATA_MAX_SECTORS` define the supported metadata device size limit. APIs are `dm_sm_metadata_init`, `dm_sm_metadata_create`, and `dm_sm_metadata_open`.

## Control flow
Construction is two-phase: allocate an initialized `dm_space_map` object, then create it for a new metadata device or open it from a stored root. Creation also reserves the superblock location.

## Dependencies
The header depends on `dm-transaction-manager.h`, which brings in transaction and block-manager types.

## Integration points
The transaction manager calls these APIs in `dm_tm_create_with_sm` and `dm_tm_open_with_sm`. The resulting object is then used through the generic `dm_space_map` interface.

## Risks
Callers must honor the maximum metadata size and preserve root buffers exactly. The superblock block must be excluded during create or metadata allocation can overwrite it.

## Test/build signals
Compile-time checks validate prototypes against `dm-space-map-metadata.c`. Runtime tests should verify create/open, max-size clamping, root serialization compatibility, and reservation of the superblock.
