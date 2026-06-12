# Research: sources/linux/fs/ocfs2/blockcheck.c

## Purpose
This file computes and validates OCFS2 metadata CRC32 plus Hamming ECC checks. It provides low-level single-buffer and multi-buffer block checking, optional debugfs counters, and high-level wrappers that only activate when the mounted filesystem advertises metadata ECC support.

## Important APIs and Data Structures
Public APIs include `ocfs2_hamming_encode()`, `ocfs2_hamming_encode_block()`, `ocfs2_hamming_fix()`, `ocfs2_hamming_fix_block()`, `ocfs2_block_check_compute()`, `ocfs2_block_check_validate()`, `ocfs2_block_check_compute_bhs()`, `ocfs2_block_check_validate_bhs()`, and the metadata-gated `ocfs2_compute_meta_ecc*()` / `ocfs2_validate_meta_ecc*()` wrappers.

The primary on-disk checksum field is `struct ocfs2_block_check`, supplied by `ocfs2_fs.h`. `struct ocfs2_blockcheck_stats` tracks checks, checksum failures, and ECC recoveries under a spinlock, with debugfs files created when `CONFIG_DEBUG_FS` is enabled.

## Control Flow
Hamming encoding walks set bits in the data, maps each data-bit position into Hamming-code space while skipping parity positions, and XORs code-bit numbers into a parity word. Fixup computes the syndrome, ignores parity-bit-only errors, and toggles the affected data bit if the syndrome falls inside the current buffer or buffer hunk.

Computing a block check zeros the check field, calculates CRC32 and ECC over disk-endian bytes, asserts that ECC fits in the on-disk field, and stores little-endian results. Validation saves the stored values, zeros the check field, tries CRC32 first, and only on failure attempts an ECC repair and rechecks CRC32. Multi-buffer variants stream CRC32 and Hamming parity across all supplied buffer heads with correct bit offsets.

## Dependencies
The file depends on Linux CRC32, bit operations, buffer-heads, debugfs, endian conversion, and OCFS2 bit helpers. It uses `ocfs2_meta_ecc()` and `OCFS2_SB()` to decide whether high-level metadata ECC is active, and masklog for error/notice messages.

## Integration Points
Metadata readers call validation wrappers after reading blocks from disk, and metadata writers call compute wrappers before writing structures that contain `ocfs2_block_check`. `buffer_head_io.c` computes ECC for superblock and backup-super writes. The filesystem-wide stats object is installed in debugfs by OCFS2 mount/debug setup.

## Risks
The check field must point inside data or callers must zero equivalent inline check fields before computing; otherwise the checksum includes stale check bytes. ECC can only repair single-bit data errors and must be followed by CRC confirmation. Multi-buffer validation mutates buffer data during repair attempts, so failed repair leaves data after attempted bit toggles unless callers discard or reread it.

## Test and Build Signals
Build coverage requires CRC32, buffer-head, debugfs stubs or debugfs proper, and OCFS2 metadata definitions. Runtime signals include valid metadata fast-path CRC success, injected single-bit metadata errors recovered by ECC with counter increments, multi-buffer structures validating across hunks, and unrecoverable corruptions returning `-EIO`.
