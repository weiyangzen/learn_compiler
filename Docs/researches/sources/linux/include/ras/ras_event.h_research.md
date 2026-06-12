# Research: sources/linux/include/ras/ras_event.h

## Purpose
`ras_event.h` declares Linux tracepoints for Reliability, Availability, and Serviceability hardware error reporting. It covers memory-controller events, ACPI CPER extended logs, ARM processor errors, non-standard CPER sections, and optional PCIe AER events.

## Important APIs/Data Structures
- `TRACE_EVENT(extlog_mem_event)` records ACPI extended memory errors when ACPI extlog support is enabled.
- `TRACE_EVENT(mc_event)` records generic EDAC memory-controller corrected and uncorrected errors.
- `TRACE_EVENT(arm_event)` records ARM processor CPER section data, including MPIDR/MIDR, state, and raw processor/context/OEM buffers.
- `TRACE_EVENT(non_standard_event)` records arbitrary CPER section GUIDs and raw payloads.
- `TRACE_EVENT(aer_event)` records PCIe AER status, severity, optional TLP header, and bus type when `CONFIG_PCIEAER` is enabled.

## Control Flow
RAS producers call the generated tracepoint functions with decoded hardware error data. Each tracepoint defines its prototype, trace entry fields, fast assignment logic, and printk-format rendering. The include guard allows multiple trace generation reads, and `trace/define_trace.h` at the end materializes the tracepoint definitions.

## Dependencies
The header depends on Linux tracepoint infrastructure, EDAC helpers, ktime, PCI/AER constants, and CPER structures/helpers. Conditional sections depend on ACPI extlog and PCIe AER configuration.

## Integration Points
This file is an integration surface for EDAC, ACPI GHES/CPER handling, ARM processor error reporting, and PCIe AER logging. User-space tracing tools consume the generated trace events through ftrace/perf/tracefs rather than direct C APIs.

## Risks
Trace entry assignment relies on CPER validation bits before using optional fields. Raw dynamic arrays must be copied with correct lengths. Formatting uses helper functions such as CPER unpackers and PCI error flag printers, so mismatched payload layout or stale constants would produce misleading diagnostics.

## Test/Build Signals
Build signals include successful tracepoint generation with `TRACE_INCLUDE_FILE` and all relevant configs. Runtime signals include visible events under tracing, correct field decoding for injected EDAC/CPER/AER errors, and no trace formatting warnings when optional fields are absent.
