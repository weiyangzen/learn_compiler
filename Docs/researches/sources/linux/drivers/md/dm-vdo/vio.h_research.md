# Research: sources/linux/drivers/md/dm-vdo/vio.h

## Purpose
`vio.h` declares the VDO I/O helper interface and inline helpers that wrap `struct vio` completions, bio-zone selection, metadata priority, continuation, and pooled VIO management.

## Important APIs/Data Structures
- `MAX_BLOCKS_PER_VIO` derives the largest VDO-block span that can fit in a bio vector array.
- `struct pooled_vio` embeds a `struct vio` with list links, caller context, and a back-pointer to `struct vio_pool`.
- `as_vio()` converts a `struct vdo_completion` back to its containing VIO after asserting completion type.
- `get_vio_bio_zone_thread_id()` and `assert_vio_in_bio_zone()` expose bio-zone thread affinity checks.
- Allocation/reset APIs include `vdo_create_bio()`, `allocate_vio_components()`, `create_multi_block_metadata_vio()`, `create_metadata_vio()`, `free_vio_components()`, `free_vio()`, `vdo_set_bio_properties()`, and reset helpers.
- Continuation/statistics APIs include `continue_vio()`, `continue_vio_after_io()`, `vdo_count_bios()`, `vdo_count_completed_bios()`, and `vio_record_metadata_io_error()`.

## Control Flow
Callers initialize or create a VIO, reset its bio with a target buffer and operation, submit it through the VDO I/O path, and use `continue_vio_after_io()` to count completion, set the next callback/thread, and enqueue the completion. Pool users request VIOs asynchronously with a `struct vdo_waiter`; callbacks receive a `struct pooled_vio` when available and must later return it.

## Dependencies
The header uses Linux bio, block-device, compiler, kernel, and list APIs. It depends on VDO completion, constants, shared types, central VDO state, and waiters from `wait-queue.h` through function declarations.

## Integration Points
Metadata modules include this header to issue VDO-managed internal I/O and to participate in the completion framework. The bio-zone helpers integrate with `struct thread_config` from `vdo.h`. The pool interface is used by components that need bounded, preallocated metadata I/O resources.

## Risks
Inline helpers assume `vio->completion.vdo`, `vio->bio`, and zone fields are initialized. `continue_vio()` preserves an earlier completion result only by setting non-success results before enqueue; incorrect result handling can mask errors. Data VIOs must not span multiple blocks, enforced in `initialize_vio()` with `BUG_ON()`. Priority conversion is intentionally narrow and only distinguishes high-priority metadata from normal metadata.

## Test/Build Signals
This header is validated by compiling VDO users under `CONFIG_DM_VDO`. Runtime signals include correct callback-thread assertions, successful metadata VIO creation/free, error propagation through `continue_vio_after_io()`, and pool users waking in FIFO order when resources are returned.
