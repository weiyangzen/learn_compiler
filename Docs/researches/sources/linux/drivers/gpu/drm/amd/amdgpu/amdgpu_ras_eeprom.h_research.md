# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ras_eeprom.h

## Purpose

`amdgpu_ras_eeprom.h` declares the AMDGPU RAS EEPROM table format and persistence API. It provides version constants, GPU health and EEPROM error enums, packed header/RAS-info/control/record structures, direct and SMU-managed EEPROM entry points, and debugfs file-operation exports used by the RAS core.

This header is the shared contract between `amdgpu_ras.c`, `amdgpu_ras_eeprom.c`, and any code that needs persistent bad-page records or SMU EEPROM wrappers.

## Important APIs And Data Structures

Version constants are `RAS_TABLE_VER_V1`, `RAS_TABLE_VER_V2_1`, and `RAS_TABLE_VER_V3`. `enum amdgpu_ras_gpu_health_status` currently distinguishes usable GPUs from GPUs retired because ECC bad pages reached the threshold. `enum amdgpu_ras_eeprom_err_type` classifies records as not applicable, recoverable, or non-recoverable.

`struct amdgpu_ras_eeprom_table_header` is the packed table header with signature, version, first-record offset, table size, and checksum. `struct amdgpu_ras_eeprom_table_ras_info` is the V2.1+ metadata area containing RMA status, health percentage, ECC page threshold, and reserved padding.

`struct amdgpu_ras_eeprom_control` is the runtime control block. It caches decoded header/RAS-info data, the base 19-bit EEPROM I2C memory address, header/info/record offsets, current and previous record counts, bad-page count, MCA/PA record counts, first record index, maximum record capacity, table mutex, bad-channel bitmap, and validity state.

`struct eeprom_table_record` is the in-memory bad-page record. It stores address/offset, retired page, timestamp, error type, bank/CU, memory channel, and MCUMC ID. It is packed for predictable layout, but the C implementation still serializes it to a different 24-byte EEPROM wire format.

Public functions cover initialization, reset, threshold check, sequential and indexed reads, append, maximum capacity query, debugfs size update, checksum/table check, checksum recovery, SMU-managed EEPROM support and wrappers, record-count refresh, and bad-page status reporting.

The header also exports `amdgpu_ras_debugfs_eeprom_size_ops` and `amdgpu_ras_debugfs_eeprom_table_ops` so the RAS core can install the EEPROM debugfs files.

## Control Flow

Typical direct EEPROM flow starts with `amdgpu_ras_eeprom_init`, which fills `amdgpu_ras_eeprom_control` and reads or creates the table. The RAS core then calls `amdgpu_ras_eeprom_read` to restore records, `amdgpu_ras_eeprom_check` to verify integrity and threshold state, and `amdgpu_ras_eeprom_append` whenever new bad pages are retired.

Reset flow uses `amdgpu_ras_eeprom_reset_table`, clearing table metadata and counters. After record changes, `amdgpu_ras_debugfs_set_ret_size` updates the debugfs inode size used by the formatted table reader.

SMU-managed flow starts with `amdgpu_ras_smu_eeprom_supported`. If true, the C implementation routes init, read, append/accounting, count refresh, and erase through wrappers such as `amdgpu_ras_smu_get_badpage_count`, `amdgpu_ras_smu_get_badpage_mca_addr`, `amdgpu_ras_smu_get_timestamp`, and `amdgpu_ras_smu_erase_ras_table`.

Failure recovery uses `amdgpu_ras_eeprom_check_and_recover`, which is declared here for callers that need to validate EEPROM data and reconstruct it from in-memory bad-page state.

## Dependencies

The header depends on Linux I2C declarations and forward-declares `struct amdgpu_device`. Its structures are embedded by `struct amdgpu_ras` from `amdgpu_ras.h`, and its record type is used by bad-page restore/save code in `amdgpu_ras.c`.

The implementation behind these declarations depends on AMDGPU EEPROM I2C helpers, reset-domain synchronization, DPM/SMU RAS callbacks, UMC address parsing, CPER/RMA reporting, and debugfs.

Because the header uses packed structures and fixed-width integer fields, it depends on consistent kernel integer types and endian-aware serialization in the C file.

## Integration Points

`amdgpu_ras.h` includes this header so `struct amdgpu_ras` can embed `struct amdgpu_ras_eeprom_control` and bad-page APIs can use `struct eeprom_table_record`.

`amdgpu_ras.c` calls these functions during recovery initialization, bad-page restore, page retirement save, debugfs reset, EEPROM corruption recovery, and RMA threshold checks. The debugfs file-operation exports are installed in the RAS debugfs directory.

SMU and PMFW integration is represented by the SMU wrapper declarations. Per-ASIC SMU code supplies the callback table indirectly through the RAS context, while users of this header call stable wrapper functions.

## Risks

The packed structures are persistent-format adjacent. Changing field sizes, order, or enum values can break compatibility with existing EEPROM data or PMFW-owned table interpretations.

`struct eeprom_table_record` should not be assumed to have the same size as the EEPROM record. The implementation explicitly encodes fields into a 24-byte wire layout with 6-byte address fields.

`amdgpu_ras_eeprom_control` combines persistent table state, runtime counters, and synchronization. Callers must treat it as owned by the EEPROM implementation and RAS core; direct mutation can desynchronize checksums, debugfs size, threshold state, or circular read/write indices.

SMU-managed EEPROM support is capability-driven. Calling SMU wrapper functions without checking support returns `-EOPNOTSUPP`, and direct-table assumptions do not apply when PMFW owns the records.

## Test And Build Signals

Build signals include successful inclusion from both RAS core and EEPROM implementation, no packed-structure or enum type warnings, and matching declarations for all exported EEPROM and SMU wrapper functions.

Runtime signals include successful EEPROM init/reset/read/append/check, correct debugfs size and table file registration, valid threshold/RMA status, SMU wrapper behavior on supported and unsupported devices, and bad-page restore/save interoperability with `amdgpu_ras.c`.

Compatibility tests should read existing V1, V2.1, and V3 tables, verify that in-memory records decode correctly, and confirm that reset or append operations preserve table integrity and checksum expectations.

