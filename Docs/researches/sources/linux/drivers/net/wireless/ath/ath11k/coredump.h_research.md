# Research: sources/linux/drivers/net/wireless/ath/ath11k/coredump.h

## Purpose
`coredump.h` declares ath11k firmware crash dump types, binary dump container formats, and devcoredump-gated APIs. It is the format contract between HIF dump collection, core reset handling, and userspace devcoredump consumers.

## Important APIs and data structures
- `ATH11K_FW_CRASH_DUMP_V2` identifies the file dump version.
- `enum ath11k_fw_crash_dump_type` enumerates paging, RDDM, remote memory, pageable, M3, none, and max/sentinel dump categories.
- `struct ath11k_tlv_dump_data` is a packed TLV record with type, length, and variable data.
- `struct ath11k_dump_file_data` is the packed top-level dump file header with magic, total length, version, chip/qrtr/bus IDs, GUID, timestamp, reserved bytes, and variable dump data.
- `ath11k_coredump_get_dump_type()`, `ath11k_coredump_upload()`, and `ath11k_coredump_collect()` are real only under `CONFIG_DEV_COREDUMP`; otherwise inline stubs return neutral values or no-op.

## Control flow
The header supports two compile-time paths. With devcoredump enabled, callers use the implementation in `coredump.c` to collect and upload dumps. Without it, the same call sites compile but dump collection and upload are disabled.

## Dependencies
The structures use kernel fixed-width endian types and `guid_t`; functions reference `struct ath11k_base` and `struct work_struct` from surrounding includes. The implementation depends on HIF and devcoredump, but this header keeps those optional behind `CONFIG_DEV_COREDUMP`.

## Integration points
`core.h` includes this header so `struct ath11k_base` can hold a dump pointer and work item. HIF code is expected to construct `struct ath11k_dump_file_data` plus TLV records. Reset/recovery code calls the declared APIs without needing to know whether devcoredump is compiled in.

## Risks
The packed dump format is userspace-visible; changing fields, sizes, or version handling can break crash analysis tools. Stub behavior means tests must explicitly enable `CONFIG_DEV_COREDUMP` to validate real dump paths. Type mapping must stay synchronized with firmware memory-region identifiers.

## Test/build signals
Compile with and without `CONFIG_DEV_COREDUMP`. Runtime validation for the enabled path is a correctly formatted devcoredump file after firmware crash, including expected magic, version, metadata, and TLV lengths.
