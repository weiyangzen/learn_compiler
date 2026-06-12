# Research: sources/linux/block/blk-integrity.c

## Purpose
`blk-integrity.c` provides block-layer helpers for metadata integrity protection, especially T10 DIF / PI style metadata. It maps user integrity payloads into requests, evaluates whether integrity-bearing requests or bios can merge, reports integrity capability through ioctls, and exports integrity configuration through sysfs.

## Important APIs And Data Structures
- `struct blk_integrity`: integrity capabilities stored in `queue->limits.integrity`.
- `struct bio_integrity_payload`: per-bio integrity metadata used by merge checks.
- Mapping / query APIs: `blk_rq_count_integrity_sg()`, `blk_get_meta_cap()`, `blk_rq_integrity_map_user()`.
- Merge APIs: `blk_integrity_merge_rq()` and `blk_integrity_merge_bio()`.
- Presentation APIs: `blk_integrity_profile_name()` and `blk_integrity_attr_group`.
- Sysfs helpers: `flag_store()`, `flag_show()`, `format_show()`, `tag_size_show()`, `protection_interval_bytes_show()`, `read_verify_*`, `write_generate_*`.

## Control Flow
`blk_rq_integrity_map_user()` builds an `iov_iter` over a user buffer, calls `bio_integrity_map_user()` to attach integrity metadata to `rq->bio`, then computes `rq->nr_integrity_segments` with `blk_rq_count_integrity_sg()` and marks the request with `REQ_INTEGRITY`.

Merge decisions are conservative. `blk_integrity_merge_rq()` and `blk_integrity_merge_bio()` first require both sides either have or do not have integrity metadata, then compare integrity flags, app tags when checked, and segment limits. Request-to-request merges also reject back-merge gaps using `integrity_req_gap_back_merge()`.

Capability reporting flows through `blk_get_meta_cap()`, which validates the ioctl encoding, inspects the disk’s `blk_integrity` structure, fills a `logical_block_metadata_cap` with interval, metadata sizes, checksum type, and reference-tag sizes, then copies the structure to user space.

Sysfs attributes expose current format and flags, while the write handlers use queue-limits update helpers to flip the inverted verification/generation flags safely on a frozen queue configuration path.

## Dependencies
- `linux/blk-integrity.h`, `linux/t10-pi.h`, and scatterlist helpers.
- Queue limits update helpers and bio integrity mapping code in adjacent block subsystems.
- User copy/ioctl helpers for capability export.

## Integration Points
- SCSI/NVMe or other integrity-capable drivers populate `queue->limits.integrity`; this file turns that into generic merge logic and user-visible capabilities.
- Request building paths call `blk_rq_integrity_map_user()` for passthrough or metadata-aware I/O.
- `blk-crypto-profile.c` explicitly checks integrity support and refuses to register hardware inline encryption on the same queue.

## Risks
- Merge correctness depends on subtle metadata compatibility, not just data adjacency; a missed flag or app-tag mismatch would corrupt protection information.
- Sysfs write semantics invert stored flags, which is easy to misunderstand when modifying the code.
- Capability reporting must stay synchronized with kernel/userspace ABI structures and checksum enum meanings.

## Test/Build Signals
- Build signals: exported symbols and sysfs group indicate wide reuse across integrity-capable drivers.
- Runtime signals: ioctl results and `/sys/block/<disk>/integrity/*` files are the primary external observability points.
- Good tests cover map-user requests, merge accept/reject cases, metadata capability ioctls for multiple checksum types, and read_verify/write_generate toggling through sysfs.
