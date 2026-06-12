# Research: sources/linux/drivers/cxl/core/trace.h

## Purpose
`trace.h` defines the CXL core tracepoint schema. It names and formats trace events for RAS/AER faults, event-log records, memory-media and DRAM events, memory-module health events, sparing events, and poison list / inject / clear activity. The file is the observability contract between runtime CXL code and kernel tracing tools.

## Important APIs/Data Structures
- Tracepoint families:
  - RAS/AER: `cxl_port_aer_uncorrectable_error`, `cxl_aer_uncorrectable_error`, `cxl_port_aer_correctable_error`, `cxl_aer_correctable_error`
  - Event-log overflow: `cxl_overflow`
  - Generic event-log payloads: `cxl_generic_event`
  - Media events: `cxl_general_media`, `cxl_dram`
  - Device health/module events: `cxl_memory_module`
  - Sparing events: `cxl_memory_sparing`
  - Poison events: `cxl_poison`
- Common formatting/assignment macros:
  - `show_uc_errs`, `show_ce_errs`
  - `CXL_EVT_TP_entry`, `CXL_EVT_TP_fast_assign`, `CXL_EVT_TP_printk`
  - many symbolic/flag decoding macros for DPA flags, component IDs, event types, validity bits, poison sources, and health states
- Key captured data structures referenced by the tracepoints:
  - `struct cxl_memdev`
  - event record payload types such as `struct cxl_event_generic`, `struct cxl_event_gen_media`, `struct cxl_event_dram`, `struct cxl_event_mem_module`, `struct cxl_event_mem_sparing`
  - `struct cxl_poison_record`

## Control Flow
- This file has no runtime control flow by itself; its “flow” is declarative macro expansion.
- Callers invoke generated `trace_cxl_*()` functions; each `TRACE_EVENT` definition describes:
  - the input parameters,
  - which fields get copied into the trace buffer,
  - which fields are transformed from little-endian or bit-packed layouts,
  - how the final event is printed.
- `CXL_EVT_TP_*` macros centralize the common event-log header handling so the generic/media/dram/module/sparing events share consistent output formatting and serial/log/header metadata.
- Several events enrich raw device records with higher-level context from the core, especially region name, region UUID, HPA/HPA alias, decoded DPA flags, and poison source strings.

## Dependencies
- Linux tracepoint infrastructure and trace formatting helpers.
- PCI, unaligned access helpers, and CXL public headers for constants and record layouts.
- Local `core.h` for region and memdev-related context used by some trace events.

## Integration Points
- Consumed directly by `ras.c` for AER/RAS logging.
- Supports event-log reporting paths elsewhere in the CXL stack by providing stable generated `trace_cxl_*()` entry points.
- Exposes rich structured data to `tracefs`, perf, ftrace, and other kernel tracing consumers without requiring ad hoc printk parsing.

## Risks
- The file hardcodes many event-layout assumptions from multiple CXL spec revisions; stale definitions would make trace output misleading even if core functionality still works.
- Tracepoint field packing includes endian conversion, bit extraction, and UUID/header copying; subtle mistakes here distort observability rather than device behavior, which can make debugging harder.
- Large trace records such as 512-byte header logs increase event size and rely on callers to provide valid buffers.

## Test/Build Signals
- High compile-time signal: any type drift in CXL event record structs or trace macros will fail builds here.
- Runtime verification comes from tracepoint emission quality: readable symbolic strings, correct region/serial association, and correctly decoded poison/media fields.
- `TRACE_INCLUDE_FILE trace` at the bottom ties the header to the instantiation unit in `trace.c`.
