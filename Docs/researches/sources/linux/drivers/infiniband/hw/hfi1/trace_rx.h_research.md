# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_rx.h

## Purpose

`trace_rx.h` declares receive-path tracepoints for packet header metadata, receive interrupts, and MMU invalidation notifications. It provides compact visibility into receive context, packet length/type/error flags, slow-path state, DMA tail mode, and invalidated memory ranges.

## Important APIs/Data Structures

- `tidtype_name()` and `show_tidtype()` map `PT_EXPECTED`, `PT_EAGER`, and `PT_INVALID`, though this header's events primarily use packet type output.
- `TRACE_SYSTEM hfi1_rx` names this trace family.
- `TRACE_EVENT(hfi1_rcvhdr)` records device, context, RHF error flags, receive type, header length, total length, eager update flag, and eager tail index.
- `TRACE_EVENT(hfi1_receive_interrupt)` records device, context, slow-path flag, and DMA rtail setting.
- `TRACE_EVENT(hfi1_mmu_invalidate)` records context/subcontext, invalidation type string, and start/end address range.

## Control Flow

`hfi1_rcvhdr` snapshots packet metadata from `struct hfi1_packet` and prints receive type through `show_packettype()`. `hfi1_receive_interrupt` snapshots receive context mode flags when an interrupt is handled. `hfi1_mmu_invalidate` stores the supplied string and address range to trace memory invalidations associated with a context/subcontext.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Uses `show_packettype()` from `trace.h`.
- Uses device trace helpers and receive header helper functions: `rhf_err_flags()`, `rhf_egr_index()`, `hfi1_is_slowpath()`, and `get_dma_rtail_setting()`.
- Depends on `struct hfi1_packet`, `struct hfi1_ctxtdata`, and context/device relationships.

## Integration Points

- Low-level receive paths can emit `hfi1_rcvhdr` during packet processing.
- Receive interrupt handlers can emit `hfi1_receive_interrupt` to correlate interrupt events with context mode.
- Memory invalidation logic can emit `hfi1_mmu_invalidate`; this complements the rbtree-focused MMU tracepoints in `trace_mmu.h`.
- `tid_rdma.c` calls `trace_input_ibhdr()` for KDETH error paths; RX traces provide adjacent packet-level metadata for those scenarios.

## Risks

- `hfi1_rcvhdr` assumes packet and receive context pointers are initialized.
- Receive type symbolic output only covers values known to `show_packettype()`.
- `hfi1_mmu_invalidate` stores the type string through trace string support, but callers should still pass stable, meaningful labels.

## Test/Build Signals

- Build signals include available packet/context fields and RHF helper functions.
- Runtime signals include packet lengths matching receive headers, expected slow-path/DMA-tail state for the context, and invalidation ranges matching memory events under test.
