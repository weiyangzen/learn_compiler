# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_trace.h

## Purpose
`iavf_trace.h` defines Linux tracepoints for IAVF Tx, Rx, and transmit-entry events. It wraps tracepoint names behind `iavf_trace()` and `iavf_trace_enabled()` so driver code can call tracepoints consistently and so the module-local trace header can be processed by `trace/define_trace.h`.

## Important APIs/Data Structures
The key macros are `TRACE_SYSTEM iavf`, `_IAVF_TRACE_NAME()`, `IAVF_TRACE_NAME()`, `iavf_trace(trace_name, args...)`, and `iavf_trace_enabled(trace_name)`. Event classes are `iavf_tx_template`, `iavf_rx_template`, and `iavf_xmit_template`.

Concrete trace events are `iavf_clean_tx_irq`, `iavf_clean_tx_irq_unmap`, `iavf_clean_rx_irq`, `iavf_clean_rx_irq_rx`, `iavf_xmit_frame_ring`, and `iavf_xmit_frame_ring_drop`. Trace entries store pointer fields for rings/descriptors/skbs/buffers plus `devname` from `ring->netdev->name`.

## Control Flow
The file uses the kernel tracepoint declaration pattern: a special guard allows multiple reads when `TRACE_HEADER_MULTI_READ` is defined, event classes define shared payload/print formats, concrete events instantiate those classes, and `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` are emitted outside the guard. Runtime trace calls in `iavf_txrx.c` fire at Tx cleanup, Rx descriptor processing, successful Rx delivery, transmit entry, and transmit drop.

## Dependencies
The file depends on `<linux/tracepoint.h>` and tracepoint macros such as `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk`. It assumes visible definitions for `struct iavf_ring`, `struct iavf_tx_desc`, `struct iavf_tx_buffer`, `struct iavf_rx_desc`, and `struct sk_buff` at inclusion sites.

## Integration Points
`iavf_txrx.c` includes this header and calls `iavf_trace(clean_tx_irq, ...)`, `iavf_trace(clean_tx_irq_unmap, ...)`, `iavf_trace(clean_rx_irq, ...)`, `iavf_trace(clean_rx_irq_rx, ...)`, `iavf_trace(xmit_frame_ring, ...)`, and `iavf_trace(xmit_frame_ring_drop, ...)`. The module build must arrange for this header to be found as `TRACE_INCLUDE_FILE iavf_trace`.

## Risks
Trace payloads store raw pointers, so traces are diagnostic rather than stable user ABI. `ring->netdev` must be valid when tracepoints execute because the fast assignment reads `ring->netdev->name`. Changes to tracepoint prototypes must stay synchronized with all call sites in `iavf_txrx.c`.

## Test/Build Signals
Build success with tracing enabled is the primary signal. Runtime validation can use ftrace/perf tracepoint discovery for the `iavf:*` events and confirm Tx/Rx workloads emit events when the tracepoints are enabled.
