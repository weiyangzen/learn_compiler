# Research: sources/linux/drivers/md/dm-io-rewind.c

## Purpose

This file provides the helper that rewinds a Device Mapper split I/O back toward the original bio position. It rebuilds `io->orig_bio` as a clone whose iterators, integrity payload, and inline encryption data unit number are adjusted so later DM processing can continue from the correct original-sector view.

## Important APIs/Data Structures

- `dm_io_rewind(struct dm_io *io, struct bio_set *bs)` is the exported entry point used by DM core code that has split and partially processed a bio.
- `dm_bvec_iter_rewind()` rewinds a `struct bvec_iter` over a bio vector array by restoring `bi_size`, `bi_idx`, and `bi_bvec_done`.
- `dm_bio_integrity_rewind()` adjusts `struct bio_integrity_payload` state when block integrity metadata is enabled.
- `dm_bio_crypt_rewind()` and `dm_bio_crypt_dun_decrement()` adjust inline encryption DUN state when `CONFIG_BLK_INLINE_ENCRYPTION` is enabled.
- `dm_bio_rewind_iter()` and `dm_bio_rewind()` coordinate sector, size, bvec, integrity, and crypto rewinds for a cloned bio.

## Control Flow

- `dm_io_rewind()` clones `io->orig_bio` from the provided bioset, rewinds the clone by the difference between the saved DM sector offset and the current original bio size, trims it to `io->sectors`, chains it to the old original bio, and replaces `io->orig_bio`.
- The main rewind path first updates integrity metadata if present, then inline encryption metadata if present, then the bio data iterator.
- `dm_bvec_iter_rewind()` handles both the simple case where the rewind stays within the current bvec and the cross-bvec case where it walks backward through earlier segments.
- `dm_bio_rewind_iter()` special-cases bios that do not advance their iterator, such as some zone or special command bios, by restoring only `bi_size`.
- After `bio_chain()`, `dm_io_rewind()` decrements `orig->__bi_remaining` because split processing already accounted for the chain reference.

## Dependencies

- `dm-core.h` supplies `struct dm_io` fields such as `orig_bio`, `sector_offset`, and `sectors`.
- Linux bio and bvec iterator helpers provide cloning, trimming, chaining, segment walking, and no-advance detection.
- Optional block integrity support provides `bio_integrity()`, `blk_get_integrity()`, `bio_integrity_bytes()`, and integrity interval helpers.
- Optional inline encryption support provides `bio_crypt_ctx`, `BLK_CRYPTO_DUN_ARRAY_SIZE`, and data-unit sizing.

## Integration Points

- This helper is part of DM core split-bio recovery. It is called after `dm_split_and_process_bio()`-style processing advances an original bio but needs to re-express the remaining work as a correctly positioned clone.
- It preserves compatibility with block integrity payloads so targets that rely on external protection information do not lose tag alignment when a bio is rewound.
- It preserves compatibility with inline encryption by rewinding the DUN along with sector and bvec state.
- The caller supplies a `bio_set`, so allocation policy stays with the DM layer that owns the bio lifecycle.

## Risks

- Rewinding past the beginning of the bio vector is detected with `WARN_ONCE`, but callers must still provide coherent `sector_offset`, `sectors`, and current bio iterator state.
- The warning in `dm_bio_rewind()` is important: callers must ensure the bio has a fixed end sector and must restore the desired size separately.
- Integrity and crypto state must remain in lockstep with data-sector rewinds. Any mismatch can produce integrity failures or wrong encryption data-unit numbers.
- `bio_chain()` reference accounting is subtle because split processing already incremented `__bi_remaining`; changing this path risks leaks or premature completion.

## Test/Build Signals

- Build coverage depends on both configurations with and without `CONFIG_BLK_DEV_INTEGRITY` and `CONFIG_BLK_INLINE_ENCRYPTION`, because the file compiles no-op stubs when those features are disabled.
- Functional tests should include multi-bvec bios, single-bvec partial rewinds, bio no-advance operations, block integrity payloads, and inline-encrypted bios.
- Runtime failure signals are the `"Attempted to rewind iter beyond bvec's boundaries"` warning, bio completion ordering problems, integrity tag mismatches, or encryption failures after split/retry paths.
