# Research: sources/linux/drivers/usb/musb/musb_trace.h

## Purpose
`musb_trace.h` declares the MUSB tracepoint set. It provides structured tracing for debug messages, OTG/controller state, register I/O, interrupts, host URBs, gadget requests, and optional CPPI41 DMA channels.

## Important APIs/data structures
- `TRACE_SYSTEM musb` names the trace subsystem.
- `MUSB_MSG_MAX` defines the maximum message size constant for log context.
- `TRACE_EVENT(musb_log)` records controller name plus formatted message.
- `TRACE_EVENT(musb_state)` records controller name, DEVCTL value, and a state description.
- Register event classes `musb_regb`, `musb_regw`, and `musb_regl` back read/write trace events for 8/16/32-bit accesses.
- `TRACE_EVENT(musb_isr)` records `int_usb`, `int_tx`, and `int_rx`.
- `DECLARE_EVENT_CLASS(musb_urb)` and derived events trace URB start, giveback, RX, TX, enqueue, and dequeue.
- `DECLARE_EVENT_CLASS(musb_req)` and derived events trace gadget request lifecycle.
- Optional `musb_cppi41` event class traces CPPI41 channel operations when `CONFIG_USB_TI_CPPI41_DMA` is enabled.

## Control flow
Tracepoint macros generate static trace event descriptors and helper functions when included by the `CREATE_TRACE_POINTS` translation unit. Other includes see declarations. Fast assignment blocks extract the data that must be stable at trace time, and print format blocks describe how trace tools render the event.

## Dependencies
It depends on Linux tracepoint headers, USB types, `musb_core.h`, and optionally `cppi_dma.h`. It uses helper macros such as `usb_pipeendpoint()` and `usb_pipein()` for URB formatting.

## Integration points
`musb_trace.c` instantiates these tracepoints. MUSB register I/O wrappers, host/gadget transfer paths, ISR paths, and DMA code call the generated `trace_musb_*` functions. The tracepoints are a low-intrusion diagnostic interface for the otherwise timing-sensitive controller paths.

## Risks
- Trace event field extraction must avoid dereferencing invalid objects after giveback/unlink; callers should trace while objects are still owned.
- Adding large or unstable fields can increase overhead in hot interrupt paths.
- Optional CPPI41 tracepoints depend on the CPPI41 channel structure and must stay in sync with that DMA implementation.
- Register tracepoints include caller pointers and MMIO addresses, which are useful for debugging but sensitive to kernel address visibility settings.

## Test/build signals
Build signals include successful preprocessing under configs with and without CPPI41 DMA. Runtime signals include events under `/sys/kernel/tracing/events/musb/`, readable URB/request/register traces, and no tracepoint format failures when MUSB transfers run.
