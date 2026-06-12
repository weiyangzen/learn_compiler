# Research: sources/linux/drivers/md/dm-vdo/types.h

## Purpose
`types.h` defines common VDO scalar typedefs, persisted enums, configuration structures, completion metadata, and the base VIO wrapper used for storage I/O. It is a foundational include for most VDO subsystems.

## Important APIs/Data Structures
Scalar typedefs name block counts, logical and physical block numbers, nonces, page numbers, slab counts, slot numbers, thread counts/ids, zones, and sequence numbers. Persisted enums include `enum vdo_state`, `enum journal_operation`, `enum partition_id`, `enum vdo_metadata_type`, block mapping state, completion type, completion priority, VIO type, and VIO priority.

Key structures include `block_map_slot`, `data_location`, `slab_config`, `thread_count_config`, `device_config`, `vdo_completion`, and `vio`. The inline helpers `vdo_state_requires_read_only_rebuild()` and `vdo_state_requires_recovery()` classify persisted VDO states.

## Control Flow
The header has only two inline state classifiers. Most control flow is implicit in data contracts: `vdo_completion` carries callback, error-handler, target thread, priority, queue entry, parent, and result for asynchronous operations; `vio` embeds a completion and wraps BIO state, data pointer, priority, type, and merge list.

## Dependencies
It includes Linux BIO, block-device, device-mapper, list, compiler-attribute, and type headers, plus local `funnel-queue.h` for completion queue linkage.

## Integration Points
All major VDO components share these types. On-disk encoders/decoders depend on persisted enum values and packed config structures. Device setup uses `device_config` and `thread_count_config`. The asynchronous execution framework and I/O submitter use `vdo_completion` and `vio`.

## Risks
The file explicitly notes that several enums are persisted on storage and values must be preserved. `thread_count_config` is packed and compared with `memcmp()`, so padding or uninitialized fields would be unsafe. Changes to `vdo_completion` or `vio` affect queueing, callback routing, and all metadata/data I/O. Small typedef widths, such as `u8` thread/zone counts and `u16` slab counts, define hard capacity assumptions.

## Test/Build Signals
Build failures will be broad if this header changes. Compatibility tests should verify persisted enum numeric values, packed structure encoding, completion callback routing, VIO BIO submission, and state-classifier behavior for dirty, replaying, recovering, force-rebuild, and upgrade states.
