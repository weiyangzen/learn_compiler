# Research: sources/linux/drivers/net/wireless/ath/ath11k/coredump.c

## Purpose
`coredump.c` provides the small runtime implementation for ath11k firmware crash dump support when devcoredump is enabled. It classifies firmware memory-region types, uploads collected dump data to the kernel devcoredump facility, and delegates dump collection to the HIF layer.

## Important APIs and data structures
- `ath11k_coredump_get_dump_type()` maps firmware/HIF region type IDs to `enum ath11k_fw_crash_dump_type`.
- `ath11k_coredump_upload()` is the workqueue callback that calls `dev_coredumpv()` with `ab->dump_data` and `ab->ath11k_coredump_len`.
- `ath11k_coredump_collect()` calls `ath11k_hif_coredump_download()` to request bus-specific dump collection.
- It uses `struct ath11k_base` fields `dump_work`, `dump_data`, and `ath11k_coredump_len`.

## Control flow
During reset/crash handling, core calls `ath11k_coredump_collect()`, which delegates the actual download to HIF. Once `ab->dump_data` is populated, `dump_work` runs `ath11k_coredump_upload()`, logs the upload, transfers buffer ownership to devcoredump, and clears the base pointer.

## Dependencies
The file depends on Linux `devcoredump`, workqueues, `hif.h` for the bus-specific download hook, `coredump.h` for formats/enums, and `debug.h` for logging.

## Integration points
`core.c` initializes `ab->dump_work` to `ath11k_coredump_upload()` and invokes collection in the reset worker. HIF implementations are responsible for filling `ab->dump_data` in the binary format declared by `coredump.h`. Userspace receives the result through standard devcoredump interfaces.

## Risks
`dev_coredumpv()` takes ownership of the buffer, so any later free of `ab->dump_data` would be a bug; the implementation sets it to `NULL` immediately. Region-type classification must match firmware/HIF constants; unrecognized types map to `FW_CRASH_DUMP_TYPE_MAX`. Dump collection is asynchronous relative to reset flow, so code must ensure `ath11k_base` and `ab->dev` remain valid while `dump_work` can run.

## Test/build signals
Build with `CONFIG_DEV_COREDUMP` enabled to include the real functions. Runtime signals include `Uploading coredump` logs after firmware crash/reset and a devcoredump entry of the expected size. Builds without devcoredump use inline no-op stubs from the header.
