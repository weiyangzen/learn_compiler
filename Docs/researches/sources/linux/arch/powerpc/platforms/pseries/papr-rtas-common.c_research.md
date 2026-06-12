# Research: sources/linux/arch/powerpc/platforms/pseries/papr-rtas-common.c

## Purpose
Provides common infrastructure for PAPR devices whose RTAS interfaces return data through serialized multi-call sequences. It builds immutable data blobs, retries whole sequences when firmware asks callers to start over, and exposes the result through anon-inode file descriptors.

## Important APIs/data structures
- Blob helpers: `struct papr_rtas_blob`, `papr_rtas_blob_has_data()`, `papr_rtas_blob_free()`, internal `papr_rtas_blob_extend()` and `papr_rtas_blob_generate()`.
- Sequence helpers: `struct papr_rtas_sequence`, `papr_rtas_sequence_set_err()`, `papr_rtas_run_sequence()`, `papr_rtas_retrieve()`, `papr_rtas_sequence_should_stop()`.
- File-interface helpers: `papr_rtas_setup_file_interface()`, `papr_rtas_common_handle_read()`, `papr_rtas_common_handle_release()`, `papr_rtas_common_handle_seek()`.

## Control flow
- Callers describe a sequence through callbacks:
  - `begin()` allocates/initializes state,
  - `work()` returns one data chunk per RTAS step until done,
  - `end()` frees state.
- `papr_rtas_setup_file_interface()` drives `papr_rtas_retrieve()`, which repeatedly runs the whole sequence while the only error is `-EAGAIN` (used for RTAS “start over” conditions) and no fatal signal is pending.
- Successful chunk returns are appended into a single immutable blob with `kvrealloc`.
- Once complete, the blob is attached as `file->private_data` of an anon-inode FD created with read/seek support.
- Generic file ops then provide `simple_read_from_buffer`, fixed-size seek, and blob cleanup on release.

## Dependencies
- Kernel memory allocation, anon-inode file creation, and signal/pending-fatal-signal helpers.
- Callers supply RTAS-specific callbacks and state structures.

## Integration points
- Reused by `papr-indices.c`, `papr-phy-attest.c`, and similar sequence-based PAPR device files.
- Centralizes consistent retry, buffering, and fd-exposure behavior across those interfaces.

## Risks
- Full-response buffering means memory usage scales with total firmware output size.
- Returning `NULL` from the blob generator is treated as allocation failure/non-data, so callers must set sequence errors carefully to avoid misclassification.
- Sequence retry is intentionally narrow: only `-EAGAIN` restarts; other errors stop immediately.

## Test/build signals
- No standalone init path; correctness is visible indirectly through sequence-based PAPR device interfaces.
- Runtime safety signal includes `pr_err_once("handle without data")` if a caller misuses the helper and exposes an empty blob.
