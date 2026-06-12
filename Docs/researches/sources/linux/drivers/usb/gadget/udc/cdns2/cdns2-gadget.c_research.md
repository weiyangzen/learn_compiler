# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-gadget.c

## Purpose
This file implements the Cadence USBHS gadget-side controller logic outside EP0-specific setup handling. It manages transfer rings, TRB allocation and completion, non-control endpoint operations, interrupt handling, pullup/start/stop, endpoint matching, DMA workarounds, on-chip FIFO assignment, suspend/resume, and UDC gadget registration.

## Important APIs and Data Structures
Externally visible helpers include `set_reg_bit_8()`, `cdns2_next_preq()`, `cdns2_select_ep()`, `cdns2_trb_virt_to_dma()`, `cdns2_gadget_giveback()`, `cdns2_gadget_ep_alloc_request()`, `cdns2_gadget_ep_free_request()`, `cdns2_gadget_ep_dequeue()`, `cdns2_halt_endpoint()`, `cdns2_gadget_suspend()`, `cdns2_gadget_resume()`, `cdns2_gadget_remove()`, and `cdns2_gadget_init()`.

Key structures are `struct cdns2_device`, `struct cdns2_endpoint`, `struct cdns2_request`, `struct cdns2_ring`, and `struct cdns2_trb`. Endpoint operations are collected in `cdns2_gadget_ep_ops`; gadget operations are collected in `cdns2_gadget_ops`.

## Control Flow
Initialization sets a 32-bit DMA mask, enables runtime PM, builds an isochronous burst optimization table, resets the controller, reads device properties for on-chip buffers and available endpoints, creates a DMA pool, initializes EP0 and non-control endpoints, allocates ZLP and EP0 buffers, registers the gadget, and requests a shared threaded IRQ.

Queueing maps requests, places them on a deferred list, prepares TRBs if the endpoint is not stalled, moves requests to the pending list, updates cycle bits with memory barriers, and rings DRDY. Completion IRQs select endpoints, clear status bits, handle TRBERR/IOC/ISP/ISOERR, advance ring dequeue state, accumulate actual lengths, give requests back, and start additional deferred requests.

Endpoint enable allocates a transfer ring, programs endpoint type, buffering, max packet, FIFO reset, DMA endpoint reset, status enables, cycle state, and transfer address. Disable stops DMA, resets endpoint state, and completes pending/deferred requests with shutdown. UDC start configures speed, resets FIFOs/toggles, assigns on-chip buffers, and enables interrupts; pullup toggles disconnect state with IRQs disabled around the transition.

## Dependencies
This file depends on `cdns2-gadget.h`, `cdns2-trace.h`, Linux DMA mapping, runtime PM, interrupts, properties, string choices, DMA pools, and MMIO polling. It calls EP0 functions implemented in `cdns2-ep0.c` and relies on local register/TRB macros from the CDNS2 headers.

## Integration Points
The gadget core enters through endpoint ops, gadget ops, match_ep, and `usb_add_gadget()`. PCI or parent driver code is expected to allocate/populate `struct cdns2_device` and call `cdns2_gadget_init()`, suspend/resume, and remove helpers. The threaded IRQ coordinates USB-level events with DMA endpoint events, including EP0 dispatch into `cdns2-ep0.c`.

## Risks
The transfer ring code is high risk: cycle bits, link TRBs, ring wrap, deferred DRDY, and the documented stale-data-address workaround must stay consistent. Isochronous paths have special first-transfer, skip, error, burst, and 4KB-boundary handling. Dequeue rewrites live TRBs into link TRBs after flushing DMA. Endpoint matching uses endpoint name parsing and `EP_CLAIMED` state. Pullup disables the IRQ while toggling configuration, so shared IRQ behavior must be correct.

## Test and Build Signals
Build should validate trace integration and all exported helper references from EP0 code. Runtime test signals include successful full/high-speed enumeration, bulk/interrupt/isochronous transfers, SG requests, ZLP handling, endpoint halt/wedge/dequeue behavior, suspend/resume and remote wake, and absence of persistent TRBERR/DESCMIS/ISOERR loops in traces.
