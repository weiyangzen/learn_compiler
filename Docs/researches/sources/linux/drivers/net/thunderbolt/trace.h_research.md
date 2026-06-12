# Research: sources/linux/drivers/net/thunderbolt/trace.h

## Purpose
`trace.h` declares tracepoints for the Thunderbolt/USB4 networking driver. The events observe DMA frame allocation/free operations, ThunderboltIP frame metadata on RX/TX, invalid RX frames, and skb-level RX/TX/consume activity.

## Important APIs/data structures
The trace system is `thunderbolt_net`. `DMA_DATA_DIRECTION_NAMES` maps DMA direction enum values to printable names. Event class `tbnet_frame` captures ring index, page pointer, DMA address, and DMA direction, and is used by `tbnet_alloc_rx_frame`, `tbnet_alloc_tx_frame`, and `tbnet_free_frame`.

Event class `tbnet_ip_frame` captures ThunderboltIP frame size, frame ID, frame index, and frame count, and is used by `tbnet_rx_ip_frame`, `tbnet_invalid_rx_ip_frame`, and `tbnet_tx_ip_frame`. Event class `tbnet_skb` captures skb address, length, data length, and fragment count, and is used by `tbnet_rx_skb`, `tbnet_tx_skb`, and `tbnet_consume_skb`.

## Control flow
The header declares event classes and concrete events through tracepoint macros. Normal users include it to get trace call prototypes. `trace.c` defines `CREATE_TRACE_POINTS` before including this header, causing the tracepoint definitions to be emitted once.

At the end, `TRACE_INCLUDE_PATH` is set to `.` and `TRACE_INCLUDE_FILE` to `trace`, then `<trace/define_trace.h>` is included so the trace generation machinery can find this local header.

## Dependencies
The header depends on `<linux/dma-direction.h>`, `<linux/skbuff.h>`, `<linux/tracepoint.h>`, endian conversion helpers, skb fragment count helpers, and the kernel tracing infrastructure.

It also depends on the Makefile providing the correct include path for trace generation and on `trace.c` being linked into the driver object.

## Integration points
`main.c` calls these trace events around buffer allocation, ring cleanup, frame RX/TX validation, and skb receive/transmit handling. Tracing users integrate through ftrace/perf/tracefs by enabling events under the `thunderbolt_net` trace system.

## Risks
Tracepoint argument types must match call sites exactly; changes to DMA address, frame header, or skb usage in `main.c` require coordinated updates here. Tracepoints should not dereference unstable packet data beyond captured fields because they may run in fast paths.

The trace include path is fragile. Moving or renaming the header requires updating `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and the Makefile's `CFLAGS_trace.o`.

## Test/build signals
Build signals include successful trace generation, no macro redefinition issues, and no call-site prototype mismatches. Runtime validation should enable each `thunderbolt_net` event while opening the interface, allocating rings, transmitting packets, receiving valid and invalid frames, and tearing the connection down.
