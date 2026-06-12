# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_trace.h

## Purpose

`i40e_trace.h` defines Linux ftrace tracepoints for selected i40e datapath events. It sets the trace subsystem name to `i40e`, provides wrapper macros so shared code can call tracepoints through `i40e_trace()`, and declares trace event formats for NAPI polling, Tx cleanup, Rx cleanup, and transmit path events.

The file is modeled after kernel trace event headers and ends by including `trace/define_trace.h` because the trace include file lives with the loadable module instead of under the kernel's central trace include path.

## Important APIs/Data Structures

Important macros include:

- `TRACE_SYSTEM i40e`: names the trace subsystem.
- `_I40E_TRACE_NAME()` and `I40E_TRACE_NAME()`: build the generated trace function name.
- `i40e_trace(trace_name, args...)`: calls the generated `trace_i40e_<trace_name>()`.
- `i40e_trace_enabled(trace_name)`: calls the generated `trace_i40e_<trace_name>_enabled()`.
- `NO_DEV`: fallback device name string for NAPI traces without an attached netdev.

Trace events/classes include:

- `TRACE_EVENT(i40e_napi_poll)`: records NAPI pointer context through device/q-vector data, budget, budget per ring, cleaned Rx/Tx counts, completion flags, IRQ number, current CPU, q-vector name, netdev name, and IRQ affinity mask.
- `DECLARE_EVENT_CLASS(i40e_tx_template)`: common fields for Tx cleanup tracepoints with `struct i40e_ring *`, `struct i40e_tx_desc *`, `struct i40e_tx_buffer *`, and netdev name.
- `DEFINE_EVENT(i40e_tx_template, i40e_clean_tx_irq)` and `i40e_clean_tx_irq_unmap`.
- `DECLARE_EVENT_CLASS(i40e_rx_template)`: common fields for Rx cleanup tracepoints with `struct i40e_ring *`, `union i40e_16byte_rx_desc *`, `struct xdp_buff *`, and netdev name.
- `DEFINE_EVENT(i40e_rx_template, i40e_clean_rx_irq)` and `i40e_clean_rx_irq_rx`.
- `DECLARE_EVENT_CLASS(i40e_xmit_template)`: common fields for transmit tracepoints with `struct sk_buff *`, `struct i40e_ring *`, and netdev name.
- `DEFINE_EVENT(i40e_xmit_template, i40e_xmit_frame_ring)` and `i40e_xmit_frame_ring_drop`.

## Control Flow

At compile time, the tracepoint macros expand into trace event metadata and generated functions. The include guard intentionally allows `TRACE_HEADER_MULTI_READ`, as required by the kernel tracepoint generation model.

At runtime, callers invoke tracepoints through the generated trace functions, preferably via `i40e_trace()`. When a tracepoint is disabled, ftrace fast paths avoid most event recording overhead. When enabled, each event runs its `TP_fast_assign` block to copy fields into the trace buffer and later formats output with `TP_printk`.

The file finishes outside the include guard by setting `TRACE_INCLUDE_PATH` to `.` and `TRACE_INCLUDE_FILE` to `i40e_trace`, then including `trace/define_trace.h`. This is required so the tracepoint definitions are generated exactly where the owning C file includes the header with trace creation enabled.

## Dependencies

The file includes `linux/tracepoint.h` and relies on surrounding driver headers to define `struct napi_struct`, `struct i40e_q_vector`, `struct i40e_ring`, `struct i40e_tx_desc`, `struct i40e_tx_buffer`, `union i40e_16byte_rx_desc`, `struct xdp_buff`, and `struct sk_buff`.

It also depends on kernel trace-event helper macros such as `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, `TP_printk`, `__field`, `__string`, `__bitmask`, `__assign_str`, and `__assign_bitmask`.

## Integration Points

Datapath code can instrument events by calling `i40e_trace(napi_poll, ...)`, `i40e_trace(clean_tx_irq, ...)`, `i40e_trace(clean_rx_irq, ...)`, or the other defined names. The wrapper is intended to let shared PF/VF-style code resolve to the correct tracepoint prefix without scattering preprocessor conditionals.

The tracepoints integrate with Linux ftrace/perf/BPF tracing infrastructure. The comment in the Tx event class notes that field ordering intentionally mirrors `TP_PROTO` so external tools such as `tplist` from bcc-tools can interpret generated argument structures.

## Risks

- Tracepoint prototypes must match call sites exactly. Any argument type/order mismatch causes compile failures or invalid trace data.
- The trace events dereference `ring->netdev->name`, `q->name`, `q->irq_num`, and `q->affinity_mask`; callers must only trace with initialized ring/q-vector objects.
- Trace payloads record raw pointer values for ring, descriptor, buffer, skb, and xdp objects. This is useful for debugging but exposes address-like data to tracing consumers.
- The include pattern is fragile by design: `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` placement must remain compatible with kernel trace generation rules.
- Adding large or expensive fields to `TP_fast_assign` can affect datapath overhead when tracepoints are enabled.

## Test/Build Signals

Build signals include successful trace header generation, no duplicate trace definition errors, and matching prototypes at call sites. Tracepoint format files under tracing infrastructure should expose the fields declared here when the module is built and loaded.

Runtime signals include enabling the `i40e:*` trace events and observing formatted NAPI, Tx cleanup, Rx cleanup, and transmit/drop events with sensible device names, queue names, CPU/IRQ data, budgets, and pointer fields. There are no standalone tests in this header; validation comes from kernel build coverage and tracing the driver under packet traffic.
