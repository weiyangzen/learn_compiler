# Research: sources/linux/drivers/scsi/fnic/fnic_trace.c

## Purpose
This file implements FNIC debug tracing and debug text formatting. It owns circular buffers for generic function trace entries and FC control-frame traces, plus helpers that format FNIC statistics and state into debugfs buffers.

## Important APIs/Data Structures
Global trace state includes `fnic_trace_entries`, `fc_trace_entries`, `fnic_trace_buf_p`, `fnic_fc_ctlr_trace_buf_p`, `fnic_tracing_enabled`, `fnic_fc_tracing_enabled`, and `fnic_fc_trace_cleared`. `fnic_trace_get_buf()` reserves generic trace slots. `fnic_get_trace_data()` formats generic trace entries with symbol names. `fnic_trace_buf_init()`/`fnic_trace_free()` allocate and free generic trace storage. `fnic_fc_trace_init()`/`fnic_fc_trace_free()` manage FC trace storage. `fnic_fc_trace_set_data()` records FC/FCoE/link frames. `fnic_fc_trace_get_data()` and `copy_and_format_trace_data()` emit formatted or raw FC trace output. `fnic_get_stats_data()` and `fnic_get_debug_info()` format runtime counters and iport/tport state.

## Control Flow
Initialization sizes buffers from module-configured page counts, allocates page-offset arrays, fills offsets at fixed entry strides, and registers debugfs nodes. Generic tracing takes a spinlock, returns the current write slot, advances write index, and advances read index on overwrite. FC tracing follows the same circular pattern, with an extra clear-on-next-write path and receive-frame padding to synthesize missing Ethernet/FCoE headers. Readers snapshot read/write indexes under the relevant spinlock and append formatted text to caller-provided buffers.

## Dependencies
The file depends on Linux vmalloc/vcalloc, spinlocks, kallsyms, time conversion, Ethernet/FCoE/FC headers, and FNIC-local structures from `fnic_io.h` and `fnic.h`. It also calls debugfs setup/teardown functions declared elsewhere in the FNIC driver.

## Integration Points
`FNIC_TRACE()` in `fnic_trace.h` writes data through `fnic_trace_get_buf()`. Debugfs file handlers call the get-data routines. FNIC error, IO, abort, reset, VLAN, firmware, and misc stats are surfaced through `fnic_get_stats_data()`, while state inspection uses `fnic_get_debug_info()`.

## Risks
The code formats while holding spinlocks, so very large buffers and symbol formatting can raise latency. Output sizes use `pages * PAGE_SIZE * 3`, so debugfs buffers must match that expectation. FC frame length is stored in `u8`, and `min_t(u8, ...)` truncates larger inputs. Circular overwrite semantics intentionally drop oldest entries when buffers fill.

## Test/Build Signals
Build signals include successful FNIC compilation with trace/debugfs dependencies. Runtime signals include successful initialization messages, readable debugfs trace/stat output, no NULL page-offset reports, and correct trace wrap behavior under sustained logging.
