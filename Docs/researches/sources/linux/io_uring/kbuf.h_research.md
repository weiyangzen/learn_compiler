# Research: sources/linux/io_uring/kbuf.h

## Purpose
This header defines the provided-buffer data model and internal APIs used by io_uring operations that select, commit, recycle, or mmap user-provided buffers.

## Important APIs/Data Structures
`io_buffer_list` represents either a legacy list of `io_buffer` objects or a mapped `io_uring_buf_ring`. `io_buffer` stores legacy address, length, buffer id, and group id. `buf_sel_arg` carries multi-buffer peek/select parameters. Declared APIs include buffer selection/peek, legacy management, ring registration/status, destroy, commit, recycle/drop, and region lookup helpers.

## Control Flow
Operation code checks `io_do_buffer_select()` before importing user buffers. Selection APIs set `REQ_F_BUFFER_SELECTED` or `REQ_F_BUFFER_RING`; completion then calls `io_put_kbuf()` or `io_put_kbufs()` to convert selected buffer state into CQE flags and commit ring heads. Recycle helpers either undo ring selection or return legacy buffers to their group unless `REQ_F_BL_NO_RECYCLE` forbids it.

## Dependencies
The header depends on UAPI io_uring buffer structs and `linux/io_uring_types.h`, including request flags, `io_ring_ctx`, `io_kiocb`, and `io_mapped_region`.

## Integration Points
It is consumed by network send/receive, read/write, uring command, memmap, and core cleanup paths. The mmap integration is exposed through `io_pbuf_get_region()`.

## Risks
The inline helpers encode buffer flag state transitions. Incorrect use can double-commit, drop a legacy buffer instead of recycling it, or omit CQE buffer metadata. Multi-buffer bundle callers must pass the number of consumed buffers consistently with byte lengths.

## Test/Build Signals
Build coverage comes from all buffer-select capable opcodes. Runtime signals are CQE buffer ids, buffer-more flags, ring head status, ENOBUFS/ENOENT failures, and successful mmap/unregister cleanup of provided-buffer rings.
