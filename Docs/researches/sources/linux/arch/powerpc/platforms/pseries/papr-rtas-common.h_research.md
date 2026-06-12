# Research: sources/linux/arch/powerpc/platforms/pseries/papr-rtas-common.h

## Purpose
Declares the shared blob/sequence/file-interface contracts used by PAPR sequence-based RTAS device implementations.

## Important APIs/data structures
- Sequence-status constants: `RTAS_SEQ_COMPLETE`, `RTAS_SEQ_MORE_DATA`, `RTAS_SEQ_START_OVER`.
- `struct papr_rtas_blob` for immutable response buffers.
- `struct papr_rtas_sequence` for caller-supplied sequence state and callbacks.
- Public helpers:
  - `papr_rtas_blob_has_data()`
  - `papr_rtas_blob_free()`
  - `papr_rtas_sequence_set_err()`
  - `papr_rtas_retrieve()`
  - `papr_rtas_setup_file_interface()`
  - `papr_rtas_sequence_should_stop()`
  - `papr_rtas_common_handle_read()`
  - `papr_rtas_common_handle_release()`
  - `papr_rtas_common_handle_seek()`

## Control flow
- Header only; it defines the callback contract that callers must follow when `papr-rtas-common.c` drives a retrieval sequence.

## Dependencies
- `<linux/types.h>` plus file/inode types supplied by inclusion context in users.

## Integration points
- Included by pSeries PAPR RTAS device implementations that need sequence buffering and file-backed result delivery.

## Risks
- The interface is simple but semantic: callers must preserve first-error behavior, return chunk lengths correctly, and free any state in `end()`.

## Test/build signals
- Build signal is successful compilation of all sequence-based PAPR device drivers against the shared declarations.
