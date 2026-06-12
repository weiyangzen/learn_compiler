# Research: sources/linux/drivers/soc/qcom/trace-rpmh.h

## Purpose
Defines RPMh tracepoints for command send and transaction completion, giving visibility into TCS messages, command addresses, data, state, and completion behavior.

## Important APIs/Data Structures
- `TRACE_SYSTEM rpmh` names the trace subsystem.
- `rpmh_tx_done` records RSC driver name, TCS message index, first command address, and data.
- `rpmh_send_msg` records RSC name, message index, RPMh state, command index/count, header, address, data, and wait flag.
- Uses `struct rsc_drv`, `struct tcs_request`, `struct tcs_cmd`, and `enum rpmh_state` from `rpmh-internal.h`.

## Control Flow
The header has no direct logic beyond tracepoint field assignment. RPMh code calls the generated trace hooks when sending commands and when an acknowledgement/completion path runs.

## Dependencies
Depends on tracepoint macros and internal RPMh structures. The header must be included from code that can see `rpmh-internal.h` definitions.

## Integration Points
Events integrate with kernel tracing as `rpmh:rpmh_send_msg` and `rpmh:rpmh_tx_done`. Symbolic state printing maps sleep, wake-only, and active-only RPMh states into readable trace output.

## Risks
Both events read `cmds[0]` or command pointers supplied by callers; invalid or empty requests would produce bad trace data or faults, so callers must only trace valid requests. Trace output includes low-level resource addresses and data values.

## Test/Build Signals
Build success requires matching RPMh internal type definitions. Runtime validation is enabling RPMh trace events and confirming sent commands and acknowledgements produce matching TCS/resource records.
