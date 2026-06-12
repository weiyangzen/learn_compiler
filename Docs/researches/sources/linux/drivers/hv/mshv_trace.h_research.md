# Research: sources/linux/drivers/hv/mshv_trace.h

## Purpose
This header declares tracepoints for the MSHV root driver. It provides observability for partition lifecycle, hypercalls, VP creation/run/teardown, root-scheduler dispatch, memory mapping, IRQ routing, ioeventfd, GPA intercept handling, and signal draining.

## Important APIs/Data Structures
- `TRACE_SYSTEM mshv` names the trace subsystem.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation at `../../drivers/hv/mshv_trace`.
- Trace events include `mshv_create_partition`, `mshv_hvcall_create_partition`, `mshv_hvcall_initialize_partition`, `mshv_partition_release`, `mshv_destroy_partition`, `mshv_hvcall_finalize_partition`, `mshv_hvcall_withdraw_memory`, `mshv_hvcall_delete_partition`, `mshv_create_vp`, `mshv_hvcall_map_vp_state_page`, `mshv_run_vp_entry/exit`, `mshv_hvcall_dispatch_vp`, `mshv_update_routing_table`, `mshv_map_user_memory`, `mshv_assign_ioeventfd`, `mshv_deassign_ioeventfd`, `mshv_vp_wait_for_hv_kick`, and `mshv_handle_gpa_intercept`.

## Control Flow
The header has no driver control flow, but each `TRACE_EVENT()` defines argument capture (`TP_PROTO`/`TP_ARGS`), fast assignment into trace entries, and printable formatting. Call sites invoke generated `trace_mshv_*()` helpers at important lifecycle and performance-sensitive points.

## Dependencies
It depends on Linux tracepoint APIs and Hyper-V HVDK types for constants such as intercept access kinds. The final `#include <trace/define_trace.h>` performs tracepoint code generation when included from `mshv_trace.c` with `CREATE_TRACE_POINTS`.

## Integration Points
`mshv_root.h` includes this header so implementation files can use generated trace helpers. `mshv_root_main.c` traces partition/VP lifecycle, dispatch, memory mapping, GPA intercepts, and waits. `mshv_root_hv_call.c` traces key hypercalls. `mshv_irq.c` traces routing table swaps. `mshv_eventfd.c` traces ioeventfd operations.

## Risks
Tracepoint argument types must match call sites exactly. Formatting should avoid dereferencing unstable pointers and should not add heavy work to hot paths. Event names and fields are user-visible diagnostic ABI, so churn can break scripts.

## Test/Build Signals
Build success requires a single `CREATE_TRACE_POINTS` definition in `mshv_trace.c`. Runtime signals include presence of `mshv` trace events in tracing, correctly formatted dispatch/memory/ioeventfd records, and no type mismatches when architecture-specific fields are compiled.
