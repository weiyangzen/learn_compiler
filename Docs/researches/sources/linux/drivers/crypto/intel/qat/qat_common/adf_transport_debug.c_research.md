# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_transport_debug.c

## Purpose
Adds debugfs and `seq_file` views for QAT transport banks and rings so developers can inspect ring configuration, head/tail state, empty bits, and message payloads.

## Important APIs/data structures
Implements `adf_ring_debugfs_add()`, `adf_ring_debugfs_rm()`, `adf_bank_debugfs_add()`, and `adf_bank_debugfs_rm()`. Uses `DEFINE_SEQ_ATTRIBUTE()` with ring and bank `seq_operations`, the internal `struct adf_etr_ring_debug_entry`, and transport state from `adf_transport_internal.h`.

## Control flow
Ring and bank debugfs files are created during transport setup. On read, the `seq_file` callbacks lock a global mutex, emit a header record at `SEQ_START_TOKEN`, then iterate either ring entries or active rings in a bank. Ring reads dump each message slot with `seq_hex_dump()`. Bank reads summarize head/tail/empty state for reserved rings by reading current CSR values.

## Dependencies
Depends on Linux `debugfs`, `seq_file`, `mutex`, slab allocation, transport internals, and CSR ops obtained through `GET_CSR_OPS()`.

## Integration points
Called from `adf_transport.c` when banks and rings are created or removed. The resulting files live under the accelerator debugfs tree beneath the `transport` directory.

## Risks
The code serializes all readers with global mutexes rather than per-object locks, which is simple but can become intrusive during heavy debugging. Reads inspect live DMA-backed ring memory without freezing producer activity, so dumps are observational rather than transactionally consistent.

## Test/build signals
This code is compiled only when `CONFIG_DEBUG_FS` is enabled; otherwise stubs in `adf_transport_internal.h` replace it. Runtime signals are creation of `transport/bank_*/config` and `ring_*` files and successful, non-crashing reads while the device is active.
