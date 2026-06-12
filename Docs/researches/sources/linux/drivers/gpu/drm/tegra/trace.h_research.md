# Research: sources/linux/drivers/gpu/drm/tegra/trace.h

## Purpose
This header declares Tegra DRM tracepoints for MMIO register reads and writes across display blocks. It provides a common event class for register accesses and specializes it for display controller, HDMI, DSI, DPAUX, and SOR components.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(register_access, ...)` defines the shared payload: `struct device *dev`, register offset, and 32-bit value.
- `DEFINE_EVENT(register_access, dc_writel/readl, ...)`, `hdmi_*`, `dsi_*`, `dpaux_*`, and `sor_*` create typed trace events.
- `TP_printk("%s %04x %08x", ...)` formats events with device name, offset, and value.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` direct `trace/define_trace.h` back to this header.

## Control Flow
The header is included normally by driver files to declare tracepoint call sites. When included by `trace.c` with `CREATE_TRACE_POINTS`, `trace/define_trace.h` generates tracepoint definitions. At runtime, helpers such as `trace_sor_writel()` are called around MMIO accesses and emit events only when the tracepoints are enabled.

## Dependencies
The file depends on Linux tracepoint macros and `struct device`. It assumes callers pass offsets in the same units they use for register helpers; SOR uses register indices before shifting to byte offsets in its accessors.

## Integration Points
Tegra display modules use these events to debug low-level register programming without open-coding logging. `sor.c` calls `trace_sor_readl()` and `trace_sor_writel()` in its inline accessors, and other Tegra display files can use their matching event names.

## Risks
Tracepoint ABI names become externally visible to tracing tools, so renaming events can break scripts. The shared event class treats offsets as unsigned integers and values as `u32`; wider registers or byte-vs-word offset mismatches would need new events or caller discipline. The trace include path is relative to the kernel trace-generation build context and can break if the file moves.

## Test/Build Signals
Build signals include successful trace header generation through `trace.c`. Runtime signals include events appearing under the `tegra` trace system, correct device names and register values in traces, and no duplicate tracepoint definition warnings.
