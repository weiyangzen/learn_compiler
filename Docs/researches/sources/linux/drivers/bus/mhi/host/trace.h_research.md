# Research: sources/linux/drivers/bus/mhi/host/trace.h

## Purpose
`trace.h` defines the ftrace/tracepoint surface for the MHI host stack. It converts the private MHI state tables into trace enums and exposes structured events for TRE generation, interrupt-vector state observation, PM transitions, event-ring decoding, and channel command updates.

## Important APIs/Data Structures
- Enum export is generated from shared macro lists: `MHI_STATE_LIST`, `MHI_PM_STATE_LIST`, `MHI_EE_LIST`, `MHI_CH_STATE_TYPE_LIST`, and `DEV_ST_TRANSITION_LIST`.
- Concrete tracepoints are `mhi_gen_tre`, `mhi_intvec_states`, `mhi_tryset_pm_state`, `mhi_data_event`, `mhi_ctrl_event`, `mhi_channel_command_start`, `mhi_channel_command_end`, and `mhi_pm_st_transition`.
- Two reusable event classes reduce duplication: `mhi_process_event_ring` for control/data event-ring records and `mhi_update_channel_state` for start/end channel state commands.
- `TPS(x)` wraps `tracepoint_string()` so constant reason strings can be emitted safely from PM/channel code.

## Control Flow
- This header is included by implementation files, but actual tracepoint definitions are instantiated when `init.c` sets `CREATE_TRACE_POINTS` before including it.
- At runtime, datapath code in `main.c` emits TRE and event traces, while PM code in `pm.c` emits state-transition and channel-command traces.
- Because the trace enums are generated from the same macro lists as the implementation’s string helpers, trace decoding stays aligned with live enum values without a second manual mapping table.

## Dependencies
- Depends on kernel tracing infrastructure from `<linux/tracepoint.h>` and `<trace/define_trace.h>`.
- Includes `../common.h` and `internal.h` so the trace schema can reference MHI packet fields, EE/state enums, and host-private transition enums.

## Integration Points
- Instrumentation consumers are ftrace, perf, and other tracepoint readers; no functional logic depends on this header, but debugging and performance analysis do.
- The file is tightly coupled to `main.c` and `pm.c`, which call the tracepoints at the key decision points in ring submission, control event handling, PM-state mutation, and channel command sequencing.

## Risks
- Because trace schema fields directly dereference MHI structures, stale or freed controller state at trace call sites could turn observability code into a crash vector if surrounding lifetime rules regress.
- Enum-list drift would make trace output misleading even if the code still compiles; this file avoids most of that risk by reusing the source macro lists directly.
- `TRACE_INCLUDE_PATH` is relative and fragile; moving files without updating it breaks trace generation.

## Test/Build Signals
- Build-time signal is successful tracepoint code generation when `CREATE_TRACE_POINTS` is enabled from `init.c`.
- Runtime validation is straightforward: enabling `mhi_host:*` trace events should show TRE submissions, event-ring contents, PM transitions, and channel command start/end pairs during normal controller activity.
- Missing or malformed symbolic state names in trace output usually point to enum-list mismatches or broken include-path generation.
