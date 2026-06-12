# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/inc/dmub_trace_buffer.h

## Purpose
`dmub_trace_buffer.h` defines a compact firmware trace-buffer format for DMUB diagnostics. It gives driver-side code a typed way to interpret trace entries emitted by firmware during boot, PHY initialization, DMCU load, performance tracing, and power-gating events.

## Important APIs/Data Structures
The main types are `enum dmucb_trace_code`, `struct dmcub_trace_buf_entry`, and `struct dmcub_trace_buf`. `struct dmcub_trace_buf_entry` stores a trace code, firmware tick count, and two trace-specific parameters. `struct dmcub_trace_buf` stores `entry_count`, `clk_freq`, and an array sized by `PERF_TRACE_MAX_ENTRY`.

The constants `LOAD_DMCU_FW`, `LOAD_PHY_FW`, `TRACE_BUF_SIZE`, and `PERF_TRACE_MAX_ENTRY` define event classes and the fixed 1 KiB buffer layout.

## Control Flow
This header does not implement executable control flow. Firmware is expected to write trace records into the buffer, increment `entry_count`, and use `clk_freq` to make ticks meaningful. Host-side diagnostic code can read the buffer and decode each entry according to `enum dmucb_trace_code`.

## Dependencies
The only explicit dependency is `dmub_cmd.h`, which supplies shared DMUB types such as `uint32_t` through its Linux includes. The trace entry shape overlaps conceptually with the trace entry definition in `dmub_cmd.h`, but this file provides a smaller named event-code enum.

## Integration Points
The trace buffer integrates with firmware boot and diagnostics paths. DCN backend diagnostic functions in this work item read scratch registers and fault registers rather than this buffer directly, but the trace buffer is part of the same DMUB debug surface and is sized by firmware metadata fields such as trace-buffer size.

## Risks
The fixed 1 KiB buffer means `PERF_TRACE_MAX_ENTRY` must remain consistent with the entry structure size and the reserved 8-byte header. Any mismatch between firmware-written entries and host interpretation can make diagnostics misleading. The enum is not self-describing, so new firmware trace codes require matching host-side knowledge.

## Test/Build Signals
Compilation validates structure and enum declarations. Runtime validation is diagnostic: after DMUB activity, `entry_count` should be bounded by `PERF_TRACE_MAX_ENTRY`, timestamps should advance according to `clk_freq`, and trace codes should map to expected boot or performance events.
