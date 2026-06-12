# Research: sources/linux/drivers/scsi/fnic/fnic_trace.h

## Purpose
This header defines the FNIC tracing ABI shared by the FNIC driver and its debugfs readers. It covers two trace streams: compact generic function traces and larger FC control-frame traces.

## Important APIs/Data Structures
`fnic_trace_dbg_t` tracks circular-buffer write/read indexes and per-entry offsets. `fnic_dbgfs_t` is the formatted output buffer wrapper. `fnic_trace_data` stores timestamp, function address, host number, tag, and five data words in a fixed 64-byte entry. `fc_trace_hdr` prefixes 256-byte FC trace entries. `FNIC_TRACE()` is the main inline-style macro used by other FNIC code to reserve and populate a trace slot.

## Control Flow
Callers test `fnic_tracing_enabled` through `FNIC_TRACE()`, obtain a slot from `fnic_trace_get_buf()`, then write timestamp/function/tag/data fields. FC trace callers use `fnic_fc_trace_set_data()` and debugfs readers use `fnic_get_trace_data()` or `fnic_fc_trace_get_data()`.

## Dependencies
The declarations rely on Linux fixed-width types, user-copy semantics for `simple_read_from_buffer`, jiffies/time formatting in the implementation, and FNIC-local debugfs support.

## Integration Points
This header is included by FNIC modules needing low-overhead tracing and by debugfs code exposing trace buffers. The frame constants identify receive, transmit, and link-event FC trace records.

## Risks
The trace formats are fixed-size and packed, so changes can break debugfs parsers. The macro embeds function addresses and assumes the global buffer has been initialized before tracing is enabled.

## Test/Build Signals
Build coverage comes from compiling FNIC with debugfs/trace users. Runtime signals are successful trace buffer initialization, readable debugfs trace files, and no NULL buffer returns under tracing load.
