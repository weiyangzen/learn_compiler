# Research: sources/linux/drivers/md/dm-vdo/io-submitter.h

## Purpose
`io-submitter.h` declares the VDO I/O submitter API and convenience wrappers for submitting data, metadata, and flush VIOs to backing storage.

## Important APIs and Data Structures
- `struct io_submitter` is opaque to callers.
- Lifecycle APIs are `vdo_make_io_submitter()`, `vdo_cleanup_io_submitter()`, and `vdo_free_io_submitter()`.
- Submission APIs are `vdo_submit_vio()`, `vdo_submit_data_vio()`, `__submit_metadata_vio()`, and `vdo_submit_metadata_vio_wait()`.
- Inline wrappers provide full-block metadata submission, sized metadata submission, and flush VIO submission.

## Control Flow
- Callers create the submitter with bio thread count, rotation interval, active request sizing, and owning `vdo`.
- Data VIOs use the data-specific API, while metadata VIOs use wrappers that choose buffer, size, callback, error handler, and operation flags.
- Flush submission uses `REQ_OP_WRITE | REQ_PREFLUSH` with no payload.

## Dependencies
- Includes Linux `bio.h`, VDO `constants.h`, and `types.h`.
- The declarations depend on forward-visible `struct vdo`, `struct vio`, `struct data_vio`, `struct vdo_completion`, and `vdo_action_fn` from included type headers.

## Integration Points
- Used by packer compressed writes, metadata readers/writers, and VDO setup/teardown.
- Exposes early synchronous metadata I/O for phases before normal work queues are available.

## Risks
- The flush wrapper carries a FIXME about whether plain `REQ_OP_FLUSH` would be more appropriate.
- Inline wrappers assume `vio->data` and `vio->block_count` are initialized consistently by callers.

## Test/Build Signals
- Compile tests should verify operation-flag typing across kernel versions.
- Behavioral tests should verify callback/error-handler delivery and that cleanup/free are called in the documented order.
