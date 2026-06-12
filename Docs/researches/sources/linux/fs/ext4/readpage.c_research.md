# Research: sources/linux/fs/ext4/readpage.c

## Purpose

`readpage.c` implements ext4 buffered read and readahead for folios. It provides an ext4-specific multipage read path that can attach post-read processing for filesystem-layer encryption and fsverity verification, while falling back to buffer-head reads for complex mapping layouts.

The file replaces generic mpage behavior for ext4 so the filesystem can combine contiguous mapped blocks into bios and still honor ext4-specific encryption, verity, inline data, and hole handling.

## Important APIs and Data Structures

- `ext4_read_folio()` is the address-space read_folio entry point.
- `ext4_readahead()` is the address-space readahead entry point.
- `ext4_mpage_readpages()` maps folios to disk blocks and submits read bios.
- `struct bio_post_read_ctx` records a bio, optional fsverity info, current post-read step, enabled steps, and work item.
- `enum bio_post_read_step` orders post-read processing as decrypt then verity.
- `ext4_init_post_read_processing()` and `ext4_exit_post_read_processing()` manage the slab cache and mempool for post-read contexts.
- `mpage_end_io()` is the bio completion handler for ext4 read bios.

## Control Flow

`ext4_read_folio()` traces the read, handles inline data first via `ext4_readpage_inline()`, obtains fsverity info when the folio is within file size, starts fsverity readahead if needed, and calls `ext4_mpage_readpages()` for one folio.

`ext4_readahead()` skips inline-data files, obtains fsverity context for reads before EOF, triggers fsverity metadata readahead, and calls the same multipage routine over the readahead control.

`ext4_mpage_readpages()` walks folios from either a single folio or `readahead_control`. For each folio, it rejects existing buffer-head folios to the fallback path, calculates logical file blocks, reuses the previous `ext4_map_blocks()` result when possible, and maps more blocks until the folio is covered. Pure holes are zeroed and completed without bio I/O. A hole after mapped data is allowed at EOF, but a non-hole after a hole or non-contiguous physical mapping causes fallback to `block_read_full_folio()`.

For contiguous mapped ranges, the function allocates or extends a read bio. Bio merging is broken by non-contiguous physical blocks, crypto incompatibility, extent boundaries, or partial-hole folios. Newly allocated bios receive fscrypt context, optional post-read context, sector position, completion handler, and `REQ_RAHEAD` for readahead.

On read completion, `mpage_end_io()` either starts post-read processing or ends the read directly. Post-read processing runs decryption work first and fsverity verification second on separate workqueues. `__read_end_io()` finally marks every bio folio read-complete and frees the post-read context from its mempool.

## Dependencies

The file depends on ext4 block mapping through `ext4_map_blocks()` and `ext4_get_block()`, inline data helpers, fscrypt, fsverity, folios, bios, block devices, buffer-head fallback reads, and tracepoints. It uses `blk_crypto_submit_bio()` so block-layer crypto context handling is part of the read submission contract.

The post-read context allocation uses a slab cache plus mempool so completion-time allocation can be guaranteed for bios that require decryption or verification.

## Integration Points

The address-space operations for ext4 call `ext4_read_folio()` and `ext4_readahead()`. Both paths converge on `ext4_mpage_readpages()`.

Encryption integration happens in two places: `fscrypt_set_bio_crypt_ctx()` configures block-layer or filesystem-layer crypto for the bio, and `fscrypt_decrypt_bio()` runs as a post-read step when filesystem-layer crypto is active.

Fsverity integration extends the read limit to `s_maxbytes` for verity inodes, triggers verity metadata readahead, and verifies bio contents after decryption. A fully hole-backed folio is verified before being marked uptodate.

The fallback to `block_read_full_folio()` preserves correctness for cases the multipage path intentionally does not handle, especially pages with existing buffers and non-contiguous mappings within one folio.

## Risks

The multipage path assumes each submitted folio maps to one contiguous physical run except for allowed trailing holes. Violating that assumption would make completion accounting difficult, so the code must keep fallback conditions strict.

Post-read processing order matters. Verity must see decrypted plaintext, so decryption precedes verification. The verity step frees the mempool context before verification because verification can recurse into readahead and need another context.

Error handling must avoid marking failed folios uptodate. Mapping errors zero and unlock the folio, bio errors flow through `folio_end_read(..., false)`, and failed decryption ends the read without further steps.

Large folios and block-size differences increase the chance of partial holes, non-contiguous blocks, or fallback paths. Changes to folio sizing or block mapping should be tested carefully.

## Test and Build Signals

Build signals include ext4 with `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, large folios, and block sizes smaller than page size. Runtime tests should cover plain reads, readahead, sparse files, EOF holes, encrypted reads, fsverity reads, encrypted plus verity reads, and fallback cases with buffer heads.

Useful signals are correct file data, zero-filled holes, verity failure detection on corrupted data, no mempool leaks, no use-after-free in post-read work, and stable performance for contiguous readahead workloads.
