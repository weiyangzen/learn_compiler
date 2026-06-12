# Research: sources/linux/fs/f2fs/iostat.h

## Purpose

`iostat.h` defines the F2FS iostat interface and its compile-time stubs. It lets the rest of F2FS call iostat accounting APIs without conditional code while hiding the implementation behind `CONFIG_F2FS_IOSTAT`.

## Important APIs/data structures

- `enum iostat_lat_type` defines latency classes: `READ_IO`, `WRITE_SYNC_IO`, `WRITE_ASYNC_IO`, and `MAX_IO_TYPE`.
- `struct iostat_lat_info` stores latency sums, peaks, and bio counts indexed by latency type and F2FS page type.
- `struct bio_iostat_ctx` carries `sbi`, submit timestamp, page type, and original `struct bio_post_read_ctx *` while a bio is in flight.
- `iostat_update_submit_ctx()` stamps `jiffies` and page type into the bound bio context.
- `get_post_read_ctx()` returns the wrapped post-read context when iostat is enabled, or returns `bio->bi_private` directly in the stub configuration.
- External APIs include `f2fs_reset_iostat()`, `f2fs_update_iostat()`, `f2fs_update_read_folio_count()`, bio context bind/unbind helpers, and module/superblock init-destroy routines.

## Control flow

With `CONFIG_F2FS_IOSTAT`, callers allocate/bind a `bio_iostat_ctx` before I/O, stamp submit metadata with `iostat_update_submit_ctx()`, and unbind/update latency on completion. Counter producers call `f2fs_update_iostat()` or `f2fs_update_read_folio_count()` directly. Without the config option, those functions compile to empty inline stubs, and the post-read context path remains compatible by treating `bio->bi_private` as the original context.

## Dependencies

The header relies on F2FS enum values such as `NR_PAGE_TYPE`, `enum page_type`, `enum iostat_type`, and `struct f2fs_sb_info` from surrounding F2FS headers. It also assumes Linux bio, inode, folio, seq_file, and jiffies types are visible to includers. The implementation functions are supplied by `iostat.c` only under `CONFIG_F2FS_IOSTAT`.

## Integration points

This is the public include used by node and I/O code that needs accounting. It normalizes feature-on and feature-off behavior, making iostat a low-friction dependency for read/write accounting, bio latency, mount initialization, and global slab/mempool lifecycle setup.

## Risks

- `iostat_update_submit_ctx()` blindly casts `bio->bi_private` to `struct bio_iostat_ctx`; callers must bind first.
- The stub `get_post_read_ctx()` returns `bio->bi_private`, so any caller that assumes a wrapper exists in both configurations would be wrong.
- `MAX_IO_TYPE` and `NR_PAGE_TYPE` drive fixed array dimensions; new page types or latency classes require synchronized updates.
- Period constants define the valid tracing window expectations, but enforcement of min/max period values must happen outside this header.

## Test/build signals

Two build configurations matter: with `CONFIG_F2FS_IOSTAT`, the external definitions in `iostat.c` must link; without it, all callers should link against inline stubs. Compile tests should include bio post-read users to verify the enabled and disabled `get_post_read_ctx()` semantics. Runtime tests should check that callers never reach submit/unbind helpers with an unbound bio in the enabled configuration.
