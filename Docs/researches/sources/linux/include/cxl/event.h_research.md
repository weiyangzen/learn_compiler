# Research: sources/linux/include/cxl/event.h

## Purpose
This header defines CXL event record layouts, CPER translation structures, protocol error sections, and work-queue hooks for delivering firmware-reported CXL errors to the CXL subsystem.

## Important APIs and Data Structures
Packed event records include common headers, media headers, generic events, general media events, DRAM events, memory module events, and memory sparing events. `union cxl_event` and `struct cxl_event_record_raw` model event-log entries. CPER-facing structures include `struct cxl_cper_event_rec`, `struct cxl_cper_work_data`, `struct cxl_cper_sec_prot_err`, `struct cxl_ras_capability_regs`, and `struct cxl_cper_prot_err_work_data`.

## Control Flow
Firmware/APEI code records CPER CXL events into queues, CXL code registers work handlers, and consumers pull records with kfifo helpers. Protocol error handling validates CPER sections, converts them into work data with severity and RAS capability data, and passes them to `cxl_cper_handle_prot_err()`.

## Dependencies
The header depends on Linux types, UUIDs, workqueue types, ACPI APEI GHES configuration, and PCIe AER configuration for protocol error support.

## Integration Points
CXL event-log handling, ACPI GHES CPER ingestion, RAS reporting, and memory error handling use this shared representation to translate firmware records into kernel work items.

## Risks
The structures mirror CXL and UEFI specifications and are packed; field size or endian mistakes break firmware interoperability. Config stubs return success or `-EOPNOTSUPP` depending on feature, so callers must handle absence. Work queue registration/unregistration must avoid races with pending CPER records.

## Test and Build Signals
Signals include builds with `CONFIG_ACPI_APEI_GHES` and `CONFIG_ACPI_APEI_PCIEAER` enabled/disabled, CPER record decode tests, protocol error validation tests, and runtime delivery of CXL media/DRAM/module events.
