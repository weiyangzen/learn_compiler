# Research: sources/linux/block/bio-integrity-fs.c

## Purpose
This file provides a filesystem-oriented wrapper around the generic bio integrity helpers. It gives submitters a small allocate/generate/free/verify API that can be used after the driver finishes with the bio, without requiring those callers to manage the low-level integrity payload object directly.

## Important APIs/Data Structures
- `struct fs_bio_integrity_buf` is a minimal container with an inline `bio_integrity_payload` and a single `bio_vec`.
- `fs_bio_integrity_alloc()` determines the required integrity action for a bio and attaches a temporary payload plus buffer if needed.
- `fs_bio_integrity_generate()` is the simple write-side helper that allocates the payload and generates metadata when integrity is required.
- `fs_bio_integrity_verify()` reinitializes the payload iterator using the caller's remembered sector and size, then verifies integrity metadata and returns an errno.
- `fs_bio_integrity_free()` releases the metadata buffer, returns the wrapper object to its mempool, and clears the bio's integrity association.

## Control Flow
At `fs_initcall` time, `fs_bio_integrity_init()` builds the slab cache and mempool that back `struct fs_bio_integrity_buf`. During I/O preparation, a caller invokes `fs_bio_integrity_alloc()`, which asks `bio_integrity_action()` what needs to happen for the bio. If no protection work is needed it returns zero; otherwise it allocates a wrapper, attaches its embedded `bip`, allocates metadata storage, and optionally seeds default guard/reference-tag checks. Write-side callers can stop there and call `bio_integrity_generate()` through `fs_bio_integrity_generate()`. Read-side callers remember the sector and size they submitted, then after the driver completes the bio they call `fs_bio_integrity_verify()`, which rebuilds `bip->bip_iter` to match the transferred region and invokes the generic verifier. Cleanup is explicit through `fs_bio_integrity_free()`.

## Dependencies
The file includes `<linux/blk-integrity.h>`, `<linux/bio-integrity.h>`, and `blk.h`. Its behavior is layered on top of the generic implementation in `bio-integrity.c`, especially `bio_integrity_action()`, `bio_integrity_init()`, `bio_integrity_alloc_buf()`, `bio_integrity_setup_default()`, `bio_integrity_generate()`, `bio_integrity_verify()`, and `bio_integrity_bytes()`.

## Integration Points
This code is aimed at higher-level block users such as filesystems that need a compact helper API instead of the automatic endio path from `bio-integrity-auto.c`. It integrates with the block layer by attaching standard `bio_integrity_payload` objects to bios, but it leaves completion policy to the caller instead of queuing work internally.

## Risks
`fs_bio_integrity_verify()` requires the submitter to remember the original sector and byte count and pass them back correctly; if those values drift, verification runs against the wrong metadata range. The API also makes cleanup explicit, so missed `fs_bio_integrity_free()` calls will leak the mempool object and leave the bio marked with `REQ_INTEGRITY`.

## Test/Build Signals
Build signals include the `fs_initcall` pool initialization and successful export of `fs_bio_integrity_generate()`. Runtime signals are successful allocation decisions from `bio_integrity_action()`, correct errno translation from `fs_bio_integrity_verify()`, and clean teardown that clears `bio->bi_integrity` and `REQ_INTEGRITY`.
