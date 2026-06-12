# Research: sources/linux/drivers/net/wireless/ath/ath12k/coredump.h

## Purpose

`coredump.h` defines ath12k firmware crash dump file/TLV format declarations and conditionally exposes coredump helpers. It is the contract between core recovery, HIF dump collection, and the Linux devcoredump upload path.

## Important APIs and Data Structures

Key constants are `ATH12K_FW_CRASH_DUMP_V2` and `COREDUMP_TLV_HDR_SIZE`. `enum ath12k_fw_crash_dump_type` enumerates supported TLV categories, including paging data, RDDM data, remote memory, pageable memory, M3 dump, no-dump marker, and MLO global data. `struct ath12k_tlv_dump_data` is a packed TLV header plus payload. `struct ath12k_dump_file_data` is the packed top-level file header containing magic, length, version, chip/QRTR/bus ids, GUID, timestamp, reserved bytes, and flexible dump data.

When `CONFIG_ATH12K_COREDUMP` is enabled, the header declares `ath12k_coredump_get_dump_type()`, `ath12k_coredump_upload()`, and `ath12k_coredump_collect()`. Otherwise it provides no-op or invalid-type inline stubs.

## Control Flow

The header has no runtime flow, but it controls whether recovery coredump calls compile to real work or no-ops. In enabled builds, core recovery collects and uploads dumps. In disabled builds, collection/upload calls are empty and dump type lookup returns `FW_CRASH_DUMP_TYPE_MAX`.

## Dependencies

The header references `enum ath12k_qmi_target_mem`, `struct ath12k_base`, and `struct work_struct`, supplied by including contexts such as `core.h`. It uses Linux `guid_t` and little-endian integer types.

## Integration Points

HIF code can build `struct ath12k_dump_file_data` and TLV records using these definitions. Core allocation stores dump fields in `struct ath12k_base` and initializes `dump_work` with the upload callback. Recovery uses these helpers during firmware reset.

## Risks

The packed file format is ABI-sensitive for userspace dump parsers. Header fields must remain little-endian where declared. Adding new dump types requires updates in both dump producers and consumers. Disabled-build stubs silently suppress crash data, so tests must account for configuration.

## Test and Build Signals

Build signals include both enabled and disabled `CONFIG_ATH12K_COREDUMP` configurations. Runtime validation for enabled builds should inspect generated devcoredump headers, TLV lengths, timestamps, GUID presence, and dump type mapping. Disabled builds should still compile recovery paths without unresolved symbols.
