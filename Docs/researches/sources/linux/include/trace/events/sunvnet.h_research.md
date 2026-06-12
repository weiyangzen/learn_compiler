# Research: sources/linux/include/trace/events/sunvnet.h

## Purpose
This header defines tracepoints for Sun virtual network ring/ack trigger behavior. It records receive walking, stopped acknowledgements, trigger sends, and skipped trigger decisions.

## Important APIs/data structures
Generated APIs include `trace_vnet_rx_one`, `trace_vnet_tx_send_stopped_ack`, `trace_vnet_tx_defer_stopped_ack`, `trace_vnet_tx_pending_stopped_ack`, `trace_vnet_rx_stopped_ack`, `trace_vnet_tx_trigger`, and `trace_vnet_skip_tx_trigger`. The shared stopped-ack event class records local session ID, remote session ID, ack end, and packet count. Other events record ring index, needs-ack flag, trigger start, error, and last trigger index.

## Control flow
Sunvnet code emits `vnet_rx_one` while walking receive entries, stopped-ack events when transmit-side acknowledgement work is sent/deferred/pending, `vnet_rx_stopped_ack` when receiving an acknowledgement, `vnet_tx_trigger` when sending a transmit trigger, and `vnet_skip_tx_trigger` when a trigger is suppressed.

## Dependencies
The header depends only on `<linux/tracepoint.h>` and caller-provided scalar Sunvnet state. It does not include Sunvnet-specific structure headers because the tracepoints pass primitive values.

## Integration points
The tracepoints integrate with Sunvnet virtual network drivers and standard tracing. Session IDs and ring indexes allow correlation of local/remote ring coordination and stopped-ack flow control.

## Risks
The events use raw integer IDs and indexes, so interpretation depends on driver context. The `err > 0 ? "(ok)" : " "` formatting in `vnet_tx_trigger` treats positive values as success-like, which consumers should understand before alerting. The closing include-guard comment references `_TRACE_SOCK_H`, which is inaccurate but not functional.

## Test/build signals
Build signals include generated `sunvnet:*` events. Runtime signals include receive walk traces with changing indexes, stopped-ack send/defer/pending sequences, trigger events with expected local/remote session IDs, and skipped-trigger records when duplicate triggers are avoided.
