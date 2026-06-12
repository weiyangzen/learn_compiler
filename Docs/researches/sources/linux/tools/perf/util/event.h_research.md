# Research: sources/linux/tools/perf/util/event.h

## Purpose

`event.h` declares perf event utility APIs and shared record-format helpers. It also defines synthesized event payload layouts and IP/memory flag masks used across perf record, report, script, auxtrace, and stat code.

## Important APIs and Data Structures

- Sample constants: `PERF_SAMPLE_MASK`, `PERF_SAMPLE_MAX_SIZE`, `struct ip_callchain`, and branch/IP flag definitions.
- Synthesized event identifiers and raw payload structs for Intel PT events and PowerPC VPA DTL entries.
- Raw-data helpers `perf_synth__raw_data()`, `perf_synth__raw_size()`, and `perf_sample__bad_synth_size()`.
- Processing prototypes for COMM, LOST, AUX, SWITCH, NAMESPACES, CGROUP, MMAP, FORK/EXIT, KSYMBOL, BPF, TEXT_POKE, and generic events.
- Formatting prototypes and address/symbol helper declarations.

## Control Flow

The header itself has no runtime control flow, but it defines the call surface where session/event loops dispatch records to `perf_event__process_*()` handlers and diagnostic code dispatches to `perf_event__fprintf_*()` formatters. Inline helpers classify guest cpumodes from perf record header `misc` bits.

## Dependencies

It includes standard I/O, Linux stddef/types, `perf/event.h`, and Linux perf event definitions through included headers. It forward-declares perf machine, DSO, sample, attr, tool, and CPU map types.

## Integration Points

This is the shared contract for event handling across perf util code. Auxtrace decoders, stat processing, session readers, scripts, and reporting code rely on its synthesized event layouts and processing/formatting declarations.

## Risks

Synthesized raw payload structs deliberately include four bytes of padding to match sample raw-data alignment; changing them can break recorded data decoding. Flag masks must stay synchronized with kernel/user ABI meanings. Header-only guest classification relies on the cpumode bits being masked correctly by callers.

## Test and Build Signals

Build signals include clean compilation against libc variants, especially the documented musl/stddef include issue. Runtime validation should decode synthesized raw events with expected sizes, classify guest records correctly, and dispatch/format all supported record types.
