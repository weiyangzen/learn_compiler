# Research: sources/linux/drivers/usb/cdns3/cdns3-debug.h

## Purpose
This header provides inline formatting helpers for Cadence CDNS3 debug and trace output. It decodes USB/device interrupt bits, endpoint interrupt bits, and transfer-ring state into human-readable strings.

## Important APIs and Data Structures
The exposed helpers are `cdns3_decode_usb_irq()`, `cdns3_decode_ep_irq()`, `cdns3_decode_epx_irq()`, `cdns3_decode_ep0_irq()`, and `cdns3_dbg_ring()`. They consume `struct cdns3_device`, `struct cdns3_endpoint`, `struct cdns3_trb`, endpoint names, speed values, and register bit masks from `cdns3-gadget.h` and `core.h`.

## Control Flow
Each decoder appends labels to a caller-provided buffer with `sprintf()` based on set bits in USB or endpoint status registers. `cdns3_dbg_ring()` prints dequeue/enqueue indexes, virtual and DMA addresses, free TRB count, cycle states, and every TRB in the endpoint ring unless the ring segment size exceeds the standard limit.

## Dependencies
The file depends on local Cadence core and gadget definitions, USB speed string helpers, little-endian TRB fields, and `cdns3_trb_virt_to_dma()` for virtual-to-DMA translation.

## Integration Points
The tracepoint definitions in the CDNS3 tracing header use these helpers to produce readable event payloads for IRQs, rings, and endpoint activity. Gadget code also relies on the same register bit definitions, keeping debug output aligned with hardware programming.

## Risks
The functions assume the caller supplies a sufficiently large writable buffer; there is no bounds checking. Any mismatch between decoded bit names and hardware definitions can mislead debugging. Ring dumping reads the whole TRB segment, so it should be used in diagnostic paths rather than hot paths with small buffers.

## Test and Build Signals
Build coverage requires CDNS3 gadget definitions and trace users to compile. Runtime signals include readable `trace_cdns3_*` output that labels connection, reset, LPM, setup, IOC, TRBERR, DESCMIS, stream, and ring events correctly during enumeration and endpoint traffic.
