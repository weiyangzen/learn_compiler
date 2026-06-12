# Research: sources/linux/io_uring/rsrc.h

## Purpose
Defines registered-resource data structures and APIs shared by fixed-file, fixed-buffer, read/write, command, and registration code.

## Important APIs/Data Structures
Defines resource types `IORING_RSRC_FILE` and `IORING_RSRC_BUFFER`, `struct io_rsrc_node`, `struct io_mapped_ubuf`, `struct io_imu_folio_data`, and constants such as `IO_VEC_CACHE_SOFT_CAP` and `IO_REGBUF_F_KBUF`. Inline helpers include `io_rsrc_node_lookup`, `io_put_rsrc_node`, `io_reset_rsrc_node`, `__io_unaccount_mem`, `io_vec_reset_iovec`, and `io_alloc_cache_vec_kasan`.

## Control Flow
The header supports lookup and ref-put control flow for table entries. Callers obtain nodes from resource tables, increment refs when caching on a request, and return them with `io_put_rsrc_node`, which frees the node when refs reach zero.

## Dependencies
Includes `linux/io_uring_types.h` and `linux/lockdep.h`; depends on ring lock discipline for resource-table mutation and on iov/bvec types from the broader kernel headers.

## Integration Points
Used by `rsrc.c`, `rw.c`, `openclose.c`, `splice.c`, `uring_cmd.c`, and registration dispatch. Fixed-buffer import and vector scratch allocation APIs are central to read/write and command paths.

## Risks
Node refcounting is plain integer state protected by `ctx->uring_lock`, so callers must respect locking assertions. Misinterpreting buffer direction flags or kernel-buffer flags can allow invalid DMA/data direction use.

## Test/Build Signals
Build confirms struct layout and prototypes match users. Runtime signals include fixed-buffer import, fixed-file close/install, command buffer selection, and KASAN-enabled cache cleanup behavior.
