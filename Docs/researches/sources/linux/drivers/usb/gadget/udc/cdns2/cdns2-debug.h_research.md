# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-debug.h

## Purpose
This header provides inline formatting helpers for Cadence USBHS gadget debugging and tracing. It decodes USB, external, DMA endpoint, transfer-ring, and TRB state into human-readable strings.

## Important APIs and Data Structures
Important helpers include `cdns2_decode_usb_irq()`, `cdns2_decode_dma_irq()`, `cdns2_decode_epx_irq()`, `cdns2_decode_ep0_irq()`, `cdns2_raw_ring()`, `cdns2_trb_type_string()`, and `cdns2_decode_trb()`. They reference `struct cdns2_endpoint`, `struct cdns2_ring`, `struct cdns2_trb`, IRQ bit macros, DMA status bits, TRB fields, and `TRBS_PER_SEGMENT`.

## Control Flow
Each function appends decoded fields into a caller-provided buffer with `scnprintf()`. `cdns2_raw_ring()` emits dequeue/enqueue/free/cycle state and, when the ring size is small enough, every TRB entry. TRB decoding switches on the TRB type and formats link or normal TRBs differently.

## Dependencies
The header assumes CDNS2 register and TRB macros plus endpoint/ring structures are already visible, typically via the main CDNS2 gadget headers. It uses kernel formatting helpers and `pr_info()` for truncation warnings.

## Integration Points
These helpers support tracepoints and debug logs in the cdns2 gadget implementation. They are formatting-only and do not mutate controller state.

## Risks
All functions trust the caller-provided buffer and size; they warn only when the return value exactly reaches `size - 1`, which may not catch all truncation patterns. `cdns2_raw_ring()` suppresses full ring dumps when `TRBS_PER_SEGMENT > 40` to control log volume. Since the header is inline, changes can affect every including translation unit.

## Test and Build Signals
Build success depends on the include order providing all CDNS2 macros and structures. Runtime signals appear in trace/debug output with decoded IRQ bits, endpoint names, ring state, and TRB contents.
