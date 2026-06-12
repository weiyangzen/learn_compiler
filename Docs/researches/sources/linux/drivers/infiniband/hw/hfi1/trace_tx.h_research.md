# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_tx.h

## Purpose

`trace_tx.h` defines the `hfi1_tx` tracepoint set for HFI1 transmit behavior. It instruments PIO availability, QP sleep/wakeup, SDMA descriptor emission, SDMA engine selection/progress, user SDMA request parsing/completion, AHG header updates, packet queue deferral/reactivation, buffer credit table activity, and AIP/IPOIB transmit queues.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_tx` names the trace subsystem.
- `parse_sdma_flags()` is declared so `hfi1_sdma_descriptor` can decode SDMA descriptor flags through `__parse_sdma_flags()`.
- QP wait tracing uses `hfi1_qpsleepwakeup_template` for `hfi1_qpwakeup` and `hfi1_qpsleep`, recording QPN, RVT send flags, HFI1 private send flags, and iowait flags.
- SDMA events capture `struct sdma_engine`, descriptor words, engine indices, AHG allocation indices, queue state, sequence numbers, and status values.
- User SDMA events expose `struct hfi1_user_sdma_pkt_q`, `struct hfi1_pkt_header`, request info words, completion states (`FREE`, `QUEUED`, `COMPLETE`, `ERROR`), TID offsets, and AHG update arrays.
- Later sections trace buffer credit table updates and AIP queue/flow/tx state.

## Control Flow

The file is passive instrumentation. Call sites in PIO, SDMA, user SDMA, and AIP transmit paths invoke generated trace functions. Events copy device identifiers and transmit state into trace records before formatting readable messages. User SDMA follows a particularly detailed trace progression: request info is logged, initial TID and data lengths are recorded, headers or AHG deltas are dumped, deferrals and wakeups are logged around SDMA wait queues, and completion status is written when descriptors finish.

Conditional compilation changes the payload of `hfi1_sdma_progress` when `CONFIG_HFI1_DEBUG_SDMA_ORDER` is enabled, adding sequence-number data for ordering diagnostics.

## Dependencies

This header depends on Linux tracepoint APIs and HFI1 transmit headers: `hfi.h`, `mad.h`, `sdma.h`, `ipoib.h`, and `user_sdma.h`. It relies on SDMA descriptor bit definitions, user SDMA request/header layouts, BCT state fields, and AIP structures. The trace include footer uses `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace_tx`.

## Integration Points

`verbs.c`, `verbs_txreq.c`, `user_sdma.c`, SDMA engine code, PIO send context code, and AIP/IPOIB transmit logic use these events. The user SDMA reportable path integrates with the completion ring and AHG logic; QP wait events integrate with the shared `iowait` infrastructure; descriptor and engine events integrate directly with SDMA queue management.

## Risks

The header mirrors several packed hardware formats: PBC, LRH, BTH, KDETH, SDMA descriptors, AHG descriptors, and credit table fields. Any format drift can make trace output wrong even if the driver still functions. Some event payloads are large, especially full user SDMA header dumps, so enabling them on hot paths may be expensive. Trace assignments dereference driver-private pointers and must be called while object lifetime is protected.

## Test/Build Signals

Build signals are successful tracepoint code generation and absence of stale struct-field errors. Runtime validation is the ability to enable `hfi1_tx:*` events and observe coherent sequences for PIO wait/wakeup, SDMA descriptor submission, user SDMA queue deferral/reactivation, AHG updates, and completions. No direct tests live in this header; coverage is through transmit-path traffic and trace collection.
