# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/error-dump.h

## Purpose
`error-dump.h` defines the on-wire/on-disk schemas for iwlwifi firmware error dumps. These structures are consumed by dump generators in the driver and by external parsers that decode devcoredump output.

## Important APIs/data structures
- Legacy dump markers and records: `IWL_FW_ERROR_DUMP_BARKER`, `struct iwl_fw_error_dump_file`, `struct iwl_fw_error_dump_data`, and `enum iwl_fw_error_dump_type`.
- Legacy payload structures for FIFO, TX command, device info, firmware monitor, PRPH, memory, receive buffer, paging, and shared-memory config data.
- INI dump marker and records: `IWL_FW_INI_ERROR_DUMP_BARKER`, `struct iwl_fw_ini_dump_file_hdr`, `struct iwl_fw_ini_error_dump_data`, `struct iwl_fw_ini_error_dump_range`, `struct iwl_fw_ini_error_dump_header`, and related monitor/special/error-table info structures.
- `enum iwl_fw_dbg_trigger` and `struct iwl_fw_error_dump_trigger_desc` describe legacy dump trigger reasons.
- `iwl_fw_error_next_data()` advances from one legacy variable-length record to the next.

## Control flow
This header has little executable flow. Dump code writes a file header, then appends one or more typed records. Legacy records advance by adding the payload length to `data->data`; INI records carry richer region headers, range counts, names, subtypes, and dump metadata.

## Dependencies
- Includes Linux types and firmware command headers for embedded `struct iwl_cmd_header`.
- Uses constants such as `FW_VER_HUMAN_READABLE_SZ`, `IWL_FW_INI_MAX_NAME`, and INI region concepts supplied through included firmware API headers.

## Integration points
- `dbg.c` fills these structures for devcoredumps.
- `dump.c` populates error IDs that appear in `struct iwl_fw_error_dump_info`.
- External dump parsers depend on stable marker values, type IDs, packing, and field semantics.

## Risks
- This is a binary ABI; reordering fields, changing enum values, or removing reserved fields can break parser compatibility.
- Variable-length records require exact length accounting from writers and defensive parsing from readers.
- Some type IDs are explicitly reserved for external utilities and must not be moved.

## Test/build signals
- Compile checks should catch missing constants and packed structure issues.
- Dump parser tests should validate both legacy and INI markers, multi-record traversal, named regions, and range payload sizes.
- Runtime coredumps should have `file_len` equal to the generated scatterlist payload size.
