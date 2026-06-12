# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_cper.c

## Purpose
`ras_cper.c` converts in-memory RAS log entries into CPER-like binary records for runtime, fatal, and RMA error reporting. It maps `ras_log_event` values to CPER record types and severities, fills headers/descriptors, and serializes ACA register snapshots into caller-provided buffers.

## Important APIs/Data Structures
The public API is `ras_cper_generate_cper()`. Internal helpers fill `cper_section_hdr`, `cper_section_descriptor`, `cper_section_runtime`, and `cper_section_fatal` structures defined in `ras_cper.h`. It consumes `struct ras_log_info` batches, `struct ras_aca_reg` arrays, CPER GUID constants, and device identity from `ras_core_get_device_system_info()`.

## Control Flow
`ras_cper_generate_cper()` derives a record size from the first trace event, checks buffer capacity, chooses generation by event, and returns `real_data_len`. Runtime events create one header with multiple descriptors/nonstandard sections. UE fatal events create one full fatal record per trace. Header filling adds timestamp, platform id, creator id, record id, and notification type.

## Dependencies
It depends on `ras.h`, `ras_core_status.h`, `ras_log_ring.h`, `ras_cper.h`, timestamp conversion in `ras_core.c`, and log event definitions in `ras_log_ring.h`.

## Integration Points
The file integrates the log ring and external CPER consumers: log batches are the input, and a packed byte buffer is the output. RMA logs get special severity handling and threshold flags.

## Risks
The generator assumes all traces in a batch share the same event. It trusts `trace_list[0]`, so empty or NULL inputs would fault. Packed structure size macros in the header must match the actual structures or offsets will corrupt output. Fatal records use repeated headers, unlike runtime multi-section records.

## Test/Build Signals
Build should validate CPER type names and size macros. Tests should cover CE, DE, UE, RMA, buffer-too-small behavior, multi-record batches, and timestamp/platform field formatting.
