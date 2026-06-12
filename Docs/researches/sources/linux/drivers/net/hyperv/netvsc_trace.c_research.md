# Research: sources/linux/drivers/net/hyperv/netvsc_trace.c

## Purpose

`netvsc_trace.c` is the tracepoint definition translation unit for the Hyper-V netvsc driver. It includes the required driver context headers, defines `CREATE_TRACE_POINTS`, and includes `netvsc_trace.h` so the tracepoint declarations in the header emit storage and registration code exactly once.

## Important APIs/Data Structures

- `CREATE_TRACE_POINTS` is the key tracepoint macro switch. Without it, `netvsc_trace.h` only declares tracepoint interfaces; with it, this file instantiates them.
- `hyperv_net.h` supplies the RNDIS, NVSP, `net_device`, `vmbus_channel`, and packet structure definitions referenced by the trace event prototypes in the header.
- `netvsc_trace.h` provides the actual `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` blocks for RNDIS and NVSP tracing.

## Control Flow

- Compilation enters this file, includes `<linux/netdevice.h>` and `hyperv_net.h`, sets `CREATE_TRACE_POINTS`, then includes `netvsc_trace.h`.
- The tracepoint framework expands the header into concrete tracepoint objects and formatting callbacks for the netvsc trace system.
- Runtime trace calls elsewhere in the Hyper-V net driver resolve to the tracepoints instantiated from this translation unit.

## Dependencies

- Linux tracepoint infrastructure from `netvsc_trace.h` and `<trace/define_trace.h>`.
- Driver-local protocol definitions from `hyperv_net.h`.
- Build-system participation is required: this C file must be compiled into the same driver module/object that calls the tracepoints, otherwise trace symbols will be missing.

## Integration Points

- `rndis_filter.c` calls tracepoints such as `trace_rndis_send()`, `trace_rndis_recv()`, and `trace_nvsp_send()`.
- Lower netvsc/NVSP code can use the `nvsp_*` tracepoints defined by the header.
- Kernel tracing tools can enable the `netvsc` trace system and consume the formatted RNDIS/NVSP events.

## Risks

- There must be exactly one `CREATE_TRACE_POINTS` instantiation for `netvsc_trace.h`; duplicating this pattern in another object would create duplicate definitions.
- The header relies on structures from `hyperv_net.h`; include order or type changes can break tracepoint compilation.
- Tracepoint ABI is not userspace UAPI, but format changes can still affect debugging scripts that parse trace output.

## Test/Build Signals

- Build signal: the driver links with one set of `netvsc` tracepoint definitions and no duplicate symbol errors.
- Runtime signal: enabling `netvsc:rndis_send`, `netvsc:rndis_recv`, `netvsc:nvsp_send`, `netvsc:nvsp_send_pkt`, or `netvsc:nvsp_recv` should produce events when the corresponding driver paths run.
- Diagnostic signal: trace output should include device names, queue/channel ids, RNDIS request ids, message types, and packet section metadata as defined in the header.
