# Research: sources/linux/drivers/net/wireless/ath/ath12k/coredump.c

## Purpose

`coredump.c` provides the enabled coredump implementation for ath12k firmware crashes. It maps QMI memory-region types to ath12k dump TLV types, asks HIF to download crash data, and uploads the prepared dump buffer to the kernel devcoredump facility.

## Important APIs and Data Structures

The exported functions are `ath12k_coredump_get_dump_type()`, `ath12k_coredump_upload()`, and `ath12k_coredump_collect()`. They use `enum ath12k_fw_crash_dump_type`, `enum ath12k_qmi_target_mem`, `struct ath12k_base`, and the base fields `dump_work`, `dump_data`, and `ath12k_coredump_len`.

## Control Flow

When recovery wants crash data, `ath12k_coredump_collect()` calls `ath12k_hif_coredump_download(ab)`. The HIF layer is expected to populate `ab->dump_data` and `ab->ath12k_coredump_len` and schedule `ab->dump_work`. `ath12k_coredump_upload()` runs as workqueue context, logs upload start, passes ownership of the buffer to `dev_coredumpv()`, and clears `ab->dump_data`.

`ath12k_coredump_get_dump_type()` maps host DDR, M3, pageable, and MLO global memory regions to dump TLVs, suppresses BDF/CALDB regions with `FW_CRASH_DUMP_NONE`, and returns `FW_CRASH_DUMP_TYPE_MAX` for unknown types.

## Dependencies

The file depends on `<linux/devcoredump.h>`, HIF coredump download support, ath12k coredump definitions, and ath12k logging. It relies on core allocation initializing `dump_work` to `ath12k_coredump_upload()`.

## Integration Points

`core.c` calls `ath12k_coredump_collect()` during reset/recovery. HIF bus-specific code supplies actual dump download details and likely uses `ath12k_coredump_get_dump_type()` to classify memory chunks. The kernel devcoredump subsystem exposes uploaded data to userspace.

## Risks

`dev_coredumpv()` takes ownership of the dump buffer, so double-free and lifetime bugs are avoided only if all producers respect that contract. There is no explicit NULL/length validation in `ath12k_coredump_upload()`, so HIF must populate fields consistently before scheduling work. Unsupported or unknown memory types are dropped or marked invalid, which can reduce diagnostic value if QMI adds new memory regions without updating this map.

## Test and Build Signals

Build coverage requires `CONFIG_ATH12K_COREDUMP` and HIF coredump symbols. Runtime signals include the "Uploading coredump" info log and a devcoredump artifact after simulated firmware assert or real crash. Validation should cover each mapped memory type, no-dump BDF/CALDB behavior, and recovery while dump upload work is pending.
