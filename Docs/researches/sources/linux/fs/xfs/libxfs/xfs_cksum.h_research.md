# Research: sources/linux/fs/xfs/libxfs/xfs_cksum.h

## Purpose
`xfs_cksum.h` provides inline CRC32c checksum helpers for XFS metadata buffers with embedded checksum fields. It supports safe verification without modifying the buffer and faster update paths that temporarily zero the checksum field before calculating the final little-endian on-disk checksum.

## Important APIs and Data Structures
- `XFS_CRC_SEED` defines the CRC32c starting seed as all bits set.
- `xfs_start_cksum_safe` computes an intermediate checksum while treating the embedded checksum field as zero without changing the buffer.
- `xfs_start_cksum_update` zeros the checksum field in-place and computes the intermediate checksum in one pass.
- `xfs_end_cksum` complements and converts the intermediate checksum to little-endian on-disk format.
- `xfs_update_cksum` writes a fresh checksum into the embedded field.
- `xfs_verify_cksum` compares the embedded checksum against a safe recomputation.

## Control Flow
- Verification uses `xfs_start_cksum_safe`: checksum bytes before `cksum_offset`, feed a local zero value for the checksum field, then checksum bytes after the field. `xfs_verify_cksum` compares the stored little-endian value to `xfs_end_cksum`.
- Update uses `xfs_start_cksum_update`: write zero directly over the embedded checksum field, compute CRC32c over the whole buffer, then `xfs_update_cksum` stores `xfs_end_cksum(crc)` at the same offset.
- Finalization is centralized in `xfs_end_cksum` so safe and update paths produce the same on-disk checksum representation.

## Dependencies
- Requires `crc32c`, `cpu_to_le32`, fixed-width integer types, and XFS/Linux endian aliases such as `__le32`, `__be32`, and `__u32`.
- Callers must supply a valid buffer pointer, total length, and checksum-field offset.
- Btree-specific checksum wrappers in `xfs_btree.c` use buffer-level helpers that are conceptually layered on this checksum behavior.

## Integration Points
- Metadata buffer verifiers can call `xfs_verify_cksum` when they cannot or must not mutate the buffer.
- Metadata writers can call `xfs_update_cksum` when they have exclusive access and need to stamp the on-disk checksum field.
- Higher-level XFS buffer helpers can wrap these inline functions for typed metadata structures with known checksum offsets.

## Risks
- The update path modifies the buffer and requires exclusive access; using it during shared verification could race or corrupt observed data.
- The safe path assumes `length` extends past `cksum_offset + sizeof(__be32)`; invalid offsets would cause incorrect reads.
- The checksum field is written as `__le32` in the update path but skipped using `sizeof(__be32)` in offset arithmetic; this is intentional because the field is 32 bits, but callers must pass the correct offset.
- Endianness conversion is essential because CRC32c returns host-endian intermediate values while XFS stores little-endian checksum results.

## Test and Build Signals
- The header is inline-only, so compile coverage comes from metadata users including it with CRC32c and endian helpers available.
- A direct test signal is that `xfs_update_cksum` followed by `xfs_verify_cksum` on the same buffer and offset should succeed.
- Another deterministic signal is that `xfs_start_cksum_safe` should not modify the buffer, while `xfs_start_cksum_update` should zero the field before the caller writes the final checksum.
