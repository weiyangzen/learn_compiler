# Research: sources/linux/drivers/md/dm-vdo/packer.c

## Purpose
`packer.c` implements VDO compressed-block packing. It batches multiple compressed data VIO fragments into one physical compressed block, writes that block through the data I/O path, coordinates shared PBN locks for the batched fragments, and drains or flushes pending compressed data during administrative transitions and flush generations.

## Important APIs and Data Structures
- Public functions: `vdo_get_compressed_block_fragment()`, `vdo_make_packer()`, `vdo_free_packer()`, `vdo_get_packer_statistics()`, `vdo_attempt_packing()`, `vdo_flush_packer()`, `vdo_remove_lock_holder_from_packer()`, `vdo_increment_packer_flush_generation()`, `vdo_drain_packer()`, `vdo_resume_packer()`, and `vdo_dump_packer()`.
- `COMPRESSED_BLOCK_1_0` and `COMPRESSED_BLOCK_1_0_SIZE` define on-disk compressed block header version/size expectations.
- Packer bins are kept sorted by `free_space` for first-best-fit selection.
- The first uncanceled VIO in a flushed bin becomes the write agent; other VIOs are linked through `compression.next_in_batch`.

## Control Flow
- `vdo_attempt_packing()` runs on the packer thread, increments in-packer stats, rejects non-normal or stale-generation VIOs, selects a bin, advances compression state, and inserts the VIO.
- Bin insertion may flush a bin before adding a too-large fragment, or after filling slots/space exactly.
- `write_bin()` removes canceled VIOs, selects an agent, initializes its compressed block header, copies other fragments into the agent block, aborts if only one fragment remains, prepares a write bio, updates stats, and submits the agent as data I/O.
- `compressed_write_end_io()` routes completion back to the allocated zone. Success releases all batched waiters through `release_compressed_write_waiter()`; errors send clients and agent back to the normal write path.
- Flush/drain paths write all non-empty bins and only finish draining once canceled-bin rendezvous state is empty.
- `vdo_get_compressed_block_fragment()` validates mapping state, block version, slot number, and fragment bounds before returning offset/size.

## Dependencies
- Kernel dependencies include atomics, block-device operation flags, bio completion, and list operations.
- VDO dependencies include admin state, completion, constants, data VIO compression state, dedupe/metadata update paths, encodings, I/O submitter, physical-zone locks, status codes, VDO state, and VIO helpers.
- Utility dependencies include logger, memory allocation, assertions, and string formatting.

## Integration Points
- The data write pipeline sends compressed VIOs to `vdo_attempt_packing()`.
- Successful compressed writes share the agent allocation lock with client VIOs and update metadata through `update_metadata_for_data_vio_write()`.
- Physical-zone lock code supports compressed write sharing and provisional reference handling.
- Flush generation changes call `vdo_increment_packer_flush_generation()` so old-generation fragments do not remain buffered.

## Risks
- Correctness depends on packer-thread affinity and data VIO compression state transitions; cancellation and rendezvous are subtle.
- Single-fragment bins intentionally abort compression, so packing effectiveness depends on bin count and workload locality.
- On-disk compressed block format relies on exact header size and version checks.
- Statistics use `READ_ONCE`/`WRITE_ONCE` rather than locks; they are approximate but must remain single-writer from the packer thread.

## Test/Build Signals
- Build requires complete data VIO, compression, physical lock, and bio submission infrastructure.
- Tests should cover fragment extraction validation, two-fragment and max-slot packing, single-fragment abort, canceled VIO removal, read-only rejection, compressed write error handling, generation flush, drain/resume, and statistics updates.
