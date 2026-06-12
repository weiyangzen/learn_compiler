# Research: sources/linux/block/bio-integrity-auto.c

## Purpose
This file supplies automatic integrity payload generation and verification for bios on protection-information-capable block devices when the submitter did not attach integrity metadata itself. It wraps a bio with temporary integrity state, generates metadata on writes, and defers expensive verification for reads into process context.

## Important APIs/Data Structures
- `struct bio_integrity_data` packages the wrapped `bio`, saved read iterator, deferred `work_struct`, inline `bio_integrity_payload`, and its single `bio_vec`.
- `bio_integrity_prep()` is the main entry point used to prepare a bio for automatic integrity handling.
- `__bio_integrity_endio()` is the completion-side hook that decides whether read verification can finish inline or must be punted to a workqueue.
- `bio_integrity_verify_fn()` performs deferred verification and completes the bio afterward.
- `bio_integrity_finish()` tears down the temporary integrity payload, frees the metadata buffer, clears `REQ_INTEGRITY`, and returns the wrapper object to the mempool.
- `blk_flush_integrity()` exposes a flush point for the dedicated integrity workqueue.

## Control Flow
Initialization happens at `subsys_initcall` time in `blk_integrity_auto_init()`, which creates a slab cache, a mempool backed by that cache, and the high-priority `kintegrityd` workqueue. For a bio needing automatic protection handling, `bio_integrity_prep()` allocates a `bio_integrity_data`, attaches its embedded `bip` to the bio via `bio_integrity_init()`, allocates integrity metadata storage, and optionally seeds default check flags. For writes, if checking is enabled, the code generates integrity metadata immediately through `bio_integrity_generate()`. For reads, it saves the original `bi_iter` so verification can later walk the same data extent. On completion, `__bio_integrity_endio()` checks whether the bio was a successful read with enabled verification bits; if so it queues `bio_integrity_verify_fn()` on `kintegrityd_wq` and delays final completion. Otherwise it frees the wrapper synchronously and lets normal completion continue.

## Dependencies
The file depends on the generic integrity helpers from `<linux/blk-integrity.h>` and `<linux/t10-pi.h>`, the block-internal declarations in `blk.h`, and generic workqueue/mempool/slab infrastructure. It relies heavily on helper functions implemented in `bio-integrity.c`, especially `bio_integrity_init()`, `bio_integrity_alloc_buf()`, `bio_integrity_setup_default()`, `bio_integrity_generate()`, `bio_integrity_verify()`, and `bio_integrity_free_buf()`.

## Integration Points
`bio_endio()`'s integrity path in the core bio layer calls into `bio_integrity_endio`, which in turn reaches this file for automatically prepared bios. Filesystems or block-layer callers that want the kernel to synthesize PI rather than supplying it explicitly call `bio_integrity_prep()`. The dedicated workqueue keeps read verification off interrupt context and therefore integrates with the block completion path rather than the submission path.

## Risks
This code deliberately mutates the bio's integrity attachment and completion timing, so callers must tolerate completion being deferred after hardware I/O has already ended. The temporary wrapper owns both the integrity payload and the metadata buffer; any mismatch between preparation and endio handling would leak memory or leave `REQ_INTEGRITY` set on a reused bio. Verification also depends on the saved iterator accurately describing the data that was read, which makes iterator corruption a high-risk failure mode.

## Test/Build Signals
Build signals are the `subsys_initcall` registration and successful linkage against the generic integrity helpers. Runtime signals include creation of the `kintegrityd` workqueue, successful mempool-backed preparation of integrity bios, and read completions that either verify successfully in process context or report errors through `bio->bi_status`.
