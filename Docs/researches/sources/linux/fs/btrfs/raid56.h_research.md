# Research: sources/linux/fs/btrfs/raid56.h

## Purpose
This header declares the Btrfs RAID5/RAID6 parity interface and the central in-memory state object used by `raid56.c`. It is the contract between the generic Btrfs bio/mapping layers, scrub/device-replace code, and the RAID56 read-rebuild, parity-write, and parity-scrub implementation.

## Important APIs/Data Structures
- `enum btrfs_rbio_ops` identifies the active operation: write/RMW, read rebuild, or parity scrub.
- `struct btrfs_raid_bio` represents one full RAID56 stripe, including all data stripes and P/Q parity stripes. It owns the original bio list, stripe-cache links, stripe-lock links, work item, page/paddr arrays, error and uptodate bitmaps, checksum buffers, and refcounting.
- `struct raid56_bio_trace_info` carries per-submitted-bio trace metadata: device id, offset within a stripe, and stripe number.
- `nr_data_stripes()` and `nr_bioc_data_stripes()` compute data-stripe counts after subtracting parity stripes.
- `RAID5_P_STRIPE`, `RAID6_Q_STRIPE`, and `is_parity_stripe()` provide special parity-stripe identifiers used by scrub/recovery logic.
- Public functions are `raid56_parity_write`, `raid56_parity_recover`, `raid56_parity_alloc_scrub_rbio`, `raid56_parity_submit_scrub_rbio`, `raid56_parity_cache_data_folios`, `btrfs_alloc_stripe_hash_table`, and `btrfs_free_stripe_hash_table`.

## Control Flow
Callers submit normal parity writes through `raid56_parity_write()`, failed reads through `raid56_parity_recover()`, and scrub parity repair through the three scrub helpers. All of these APIs allocate or consume a `struct btrfs_raid_bio`, then the implementation queues work on the RAID56 worker path.

The header documents how `btrfs_raid_bio` locates sectors. Higher-layer bio memory is indexed through `bio_paddrs[]`, while internally allocated stripe memory is indexed through `stripe_pages[]` and `stripe_paddrs[]`. A sector is addressed by stripe number, sector number within the stripe, and step number for sectors larger than pages.

## Dependencies
This header depends on Linux list, spinlock, bio, refcount, workqueue, and type definitions. It includes `volumes.h` for `struct btrfs_io_context`, chunk maps, parity-count helpers, and stripe layout metadata. It forward-declares Btrfs filesystem and device types to keep the public interface narrow.

## Integration Points
- `bio.c` uses `raid56_parity_write()` for RAID56 data writes and `raid56_parity_recover()` for failed RAID56 reads.
- Scrub and device-replace code use the scrub allocation, cache, and submit helpers to verify or repair parity stripes.
- Filesystem mount/unmount setup calls the stripe hash table allocation/free functions.
- Tracepoints consume `raid56_bio_trace_info` to report the physical device and stripe chosen for RAID56 I/O.

## Risks
- `struct btrfs_raid_bio` exposes many fields that are tightly coupled to `raid56.c`; changing sizes, ownership rules, or bitmap meanings can break locking, cache reuse, or recovery.
- The paddr-array model has different behavior for sectorsize larger than page size versus sectorsize smaller than or equal to page size. Consumers must honor `sector_nsteps`.
- `finish_pbitmap` and `dbitmap` are embedded unsigned-long bitmaps sized by assumptions about `BTRFS_STRIPE_LEN / sectorsize`; those assumptions are asserted in the implementation.
- The special parity stripe identifiers are not normal array indexes and must only be used in code paths that explicitly expect them.

## Test/Build Signals
- Build success requires all declared APIs to match `raid56.c` definitions and callers in bio, scrub, mount, and device-replace code.
- RAID56 functional signals include successful parity writes, read rebuild after one failed RAID5 stripe, RAID6 rebuild with one or two failed stripes, scrub parity repair, and device-replace duplication.
- Debug/assertion signals should cover sectorsize/page-size combinations, stripe count bounds, and valid paddr indexing.
