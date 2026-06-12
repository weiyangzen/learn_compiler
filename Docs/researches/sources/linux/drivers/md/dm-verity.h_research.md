# Research: sources/linux/drivers/md/dm-verity.h

## Purpose
`dm-verity.h` defines the shared dm-verity target state, per-I/O verification state, enums, and exported helper prototypes used by the main target plus optional FEC, signature, and LoadPin integration files.

## Important APIs/Data Structures
- `DM_VERITY_MAX_LEVELS` bounds Merkle tree depth.
- `enum verity_mode` defines corruption/I/O policies: EIO, logging, restart, and panic.
- `enum verity_block_type` distinguishes data and metadata hash-tree blocks.
- `struct dm_verity` stores data/hash devices, target pointer, bufio client, hash algorithm state, root digest, salt, zero digest, optional signature fields, geometry, error modes, workqueue, hash-level starts, optional FEC pointer, validated-block bitset, signature key description, dm-io client, and recheck pool.
- `struct dm_verity_io` stores original bio endio, iterator, block range, verification flags, optional FEC I/O, work item, temporary digest, pending block queue, and variable hash context.
- Exported helpers include `verity_hash()`, `verity_hash_for_block()`, `dm_is_verity_target()`, `dm_verity_get_mode()`, and `dm_verity_get_root_digest()`.

## Control Flow
The main target allocates one `struct dm_verity` per target and one `struct dm_verity_io` per mapped bio. Reads are mapped to the data device, then completion work uses the per-I/O iterator, digest buffers, pending block slots, and hash context to validate blocks. Optional modules access shared state through the FEC pointer, signature fields, and exported helper functions.

## Dependencies
The header includes dm-io, dm-bufio, device-mapper, interrupt, crypto shash, and SHA-2 headers. Security-related signature fields are present only under `CONFIG_SECURITY`, and FEC per-I/O state is present only under `CONFIG_DM_VERITY_FEC`.

## Integration Points
`dm-verity-target.c` owns the main implementation. `dm-verity-fec.c` uses the target and per-I/O structures for correction. `dm-verity-verify-sig.c` uses `signature_key_desc` and signature option state. `dm-verity-loadpin.c` uses exported helpers to inspect live targets.

## Risks
`struct dm_verity_io` ends with a union whose `shash` member can be variable-length by allocation sizing, so `ti->per_io_data_size` alignment and sizing must remain correct. The bit fields in `struct dm_verity` affect security behavior and must be initialized deliberately. Exported root digest retrieval returns a copy that callers must free.

## Test/Build Signals
This header is compiled whenever `CONFIG_DM_VERITY` is enabled. Build matrix coverage should include FEC on/off, root-hash signature on/off, security on/off, SHA-256 library optimization on/off, and callers that rely on exported target inspection helpers.
