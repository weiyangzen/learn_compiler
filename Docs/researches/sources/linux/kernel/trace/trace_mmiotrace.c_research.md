# Research: sources/linux/kernel/trace/trace_mmiotrace.c

## Purpose

This file implements the `mmiotrace` tracer for recording memory-mapped I/O reads, writes, mappings, unmaps, and textual marks. It also emits a pipe header containing PCI device metadata so user-space decoders can correlate MMIO activity with devices.

## Important APIs and Data Structures

- `struct header_iter` holds the current `pci_dev` while emitting the initial PCI header stream.
- `mmio_trace_array` points to the active trace array used by external MMIO instrumentation callbacks.
- `overrun_detected`, `prev_overruns`, and `dropped_count` track lost events from ring-buffer overruns and failed reservations.
- Tracer callbacks include `mmio_trace_init()`, `mmio_trace_reset()`, `mmio_trace_start()`, `mmio_pipe_open()`, `mmio_close()`, `mmio_read()`, and `mmio_print_line()`.
- Print helpers `mmio_print_rw()`, `mmio_print_map()`, and `mmio_print_mark()` render MMIO events in the tracer's text protocol.
- External recording APIs are `mmio_trace_rw()`, `mmio_trace_mapping()`, and `mmio_trace_printk()`.

## Control Flow

`device_initcall(init_mmio_trace)` registers `mmio_tracer`. Enabling it stores the active trace array, resets state, and calls `enable_mmiotrace()`. Reset disables MMIO instrumentation, clears buffers and loss state, and clears the active array pointer. When the trace pipe opens, the code writes a version header and starts iterating PCI devices. Reads first report lost-event markers, then emit one `PCIDEV` line per PCI device until the header iterator is exhausted. Normal trace entries are formatted by opcode: read/write events become `R`/`W`/`UNKNOWN`, map events become `MAP`/`UNMAP`, and print entries become `MARK`. MMIO instrumentation callbacks reserve ring-buffer events and commit copies of `mmiotrace_rw` or `mmiotrace_map`.

## Dependencies

The tracer depends on `linux/mmiotrace.h`, PCI device enumeration, ring-buffer trace reservation helpers, `trace_output.h`, and generic trace tracer registration. It also depends on the external MMIO instrumentation implementation behind `enable_mmiotrace()` and `disable_mmiotrace()`.

## Integration Points

The file integrates with the trace core as a `struct tracer` named `mmiotrace`, with `.pipe_open`, `.read`, and `.print_line` specialized for the mmiotrace textual protocol. External MMIO hooks call `mmio_trace_rw()` and `mmio_trace_mapping()` to record events into the active trace array. `mmio_trace_printk()` routes marks through `trace_vprintk()`.

## Risks

- `mmio_trace_array` is used by external callbacks; callbacks after reset or before init would dereference a null or stale trace array unless external mmiotrace enabling prevents that.
- Lost-event accounting combines explicit reservation failures and ring-buffer overruns, so inaccurate `prev_overruns` handling can misreport losses.
- `mmio_close()` notes that it is not called when the pipe is closed, so `header_iter` lifetime may depend on trace iterator behavior outside this file.
- The scoped source contains a duplicated `trace_seq_printf(s,` line in `mmio_print_rw()`, which is a direct compile-time risk in this local tree.

## Test and Build Signals

Build requires MMIO tracing and PCI support. Runtime signals include successful selection of `current_tracer=mmiotrace`, trace pipe output beginning with `VERSION 20070824` and `PCIDEV` lines, correctly formatted `R`, `W`, `MAP`, `UNMAP`, and `MARK` records, warning on lost events, and clean enable/disable of the underlying MMIO instrumentation.
