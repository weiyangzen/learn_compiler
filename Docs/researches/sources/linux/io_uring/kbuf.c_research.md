# Research: sources/linux/io_uring/kbuf.c

## Purpose
This file implements io_uring provided-buffer management. It supports legacy kernel-owned buffer lists, mapped buffer rings, incremental consumption, selection/peek APIs for recv/send paths, buffer recycling, registration/unregistration, status reporting, and teardown.

## Important APIs/Data Structures
Key functions are `io_buffer_select()`, `io_buffers_select()`, `io_buffers_peek()`, `io_kbuf_commit()`, `io_kbuf_recycle_legacy()`, `io_kbuf_drop_legacy()`, `io_destroy_buffers()`, `io_manage_buffers_legacy()`, `io_register_pbuf_ring()`, `io_unregister_pbuf_ring()`, `io_register_pbuf_status()`, and `io_pbuf_get_region()`. Important structures include `io_buffer_list`, `io_buffer`, `buf_sel_arg`, `io_br_sel`, and local `io_provide_buf`.

## Control Flow
Legacy provide/remove operations parse SQE fields, create or find a buffer list by buffer group id, then add or remove `io_buffer` entries. Ring-based registration validates `io_uring_buf_reg`, creates an `io_mapped_region`, initializes head/mask/flags, and publishes the list in `ctx->io_bl_xa`. Selection locks the ring, finds the group, chooses either a legacy list entry or a user-visible ring entry, and marks request flags for selected or ring buffers. Completion paths call `io_put_kbuf*()` which commits consumed buffers and sets CQE buffer flags.

## Dependencies
This file depends on `io_uring.h` for request flags and locking, `opdef.h` for opcode context, and `memmap.h` for ring-backed memory regions. It uses xarrays, lists, user access validation, mm accounting through mapped regions, and UAPI provided-buffer structs.

## Integration Points
Network receive/send paths use `io_buffer_select()`, `io_buffers_select()`, and `io_buffers_peek()` for buffer-select, bundle, and multishot behavior. `memmap.c` calls `io_pbuf_get_region()` to satisfy mmap offsets for provided-buffer rings. Core teardown calls `io_destroy_buffers()` from ring cleanup.

## Risks
Buffer ownership is sensitive when requests leave the submit lock and run in io-wq; unlocked selection must commit immediately or prevent recycling races. Incremental buffer accounting can leave partial buffers live, so `min_left_sub_one` and `REQ_F_BUF_MORE` handling must remain consistent. Xarray publication is protected by `mmap_lock`; changing lock ordering can race mmap lookup and unregister.

## Test/Build Signals
Useful signals include provide/remove buffer op results, `IORING_CQE_F_BUFFER` and `IORING_CQE_F_BUF_MORE` completions, buffer-ring mmap behavior, invalid `bgid`/`bid`/entry-count rejections, status head reporting, and teardown without leaked buffers. Bundle and multishot network tests exercise most selection and commit paths.
