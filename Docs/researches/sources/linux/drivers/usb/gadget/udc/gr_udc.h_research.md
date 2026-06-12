# Research: sources/linux/drivers/usb/gadget/udc/gr_udc.h

## Purpose

This header defines the Aeroflex Gaisler GRUSBDC register map, bit fields, DMA descriptor format, endpoint/request/controller private structures, and EP0 states used by `gr_udc.c`. It captures both the AMBA bus register interface and the software objects needed to expose the controller as a Linux USB gadget UDC.

## Important APIs and Data Structures

- `GR_MAXEP` sets the maximum number of endpoints per direction to 16.
- `struct gr_epregs` maps one endpoint register group, with `epctrl`, either slave or DMA control/address registers, and `epstat`.
- `struct gr_regs` maps all OUT endpoint register groups, all IN endpoint register groups, and global `control`/`status` registers.
- `GR_EPCTRL_*`, `GR_DMACTRL_*`, `GR_EPSTAT_*`, `GR_CONTROL_*`, and `GR_STATUS_*` macros define endpoint configuration, DMA control, endpoint buffer status, global control, and global status fields.
- `struct gr_dma_desc` is the hardware DMA descriptor format plus software-only physical and virtual chain fields. Descriptor control bits distinguish IN and OUT enable, interrupt, next, packet interrupt, more/last, setup, and length flags.
- `struct gr_ep` embeds `struct usb_ep`, private endpoint metadata, hardware register pointer, transfer queue, global endpoint list node, and coherent tail bounce buffer for OUT requests.
- `struct gr_request` embeds `struct usb_request`, request queue linkage, descriptor-chain pointers, odd-tail accounting, and a setup-packet flag.
- `enum gr_ep0state` distinguishes disconnect, setup, IN data, OUT data, IN status, OUT status, stall, and suspend phases.
- `struct gr_udc` embeds `struct usb_gadget`, IN/OUT endpoint arrays, gadget driver pointer, descriptor pool, EP0 persistent requests, register base, IRQ numbers, state flags, remote wakeup/test state, endpoint counts, endpoint list, and controller lock.

## Control Flow

The header itself is declarative, but it drives the C file's control model. Hardware endpoint registers are split by direction into `epo[]` and `epi[]`, matching the driver's separate software endpoint arrays. Endpoint control bits encode transfer type, max payload, transaction count, valid/disable/halt, buffer clear, control stall, and IN packet interrupt behavior.

DMA descriptors form linked chains through `next` for hardware and `next_desc` for software. Requests track first/current/last descriptors so queueing can hand the chain to hardware and interrupt handling can advance OUT descriptors one by one or complete IN requests after the final packet leaves hardware buffers.

EP0 state tracks whether the next EP0 event should be treated as setup, data, status, stall recovery, or suspend recovery. The controller structure keeps persistent EP0 IN and OUT request objects so the C file can requeue setup reception and internal standard responses without allocating during every control transfer.

## Dependencies

- The header relies on Linux USB gadget types and kernel list, DMA, spinlock, and device types being included before use by the C file.
- Register access is big-endian in `gr_udc.c`; the header's `u32` fields represent hardware registers and descriptor words.
- DMA descriptors must satisfy hardware alignment and layout expectations from the GRUSBDC core.
- Device-tree/platform code supplies register resources, IRQs, endpoint counts through hardware status, and optional endpoint buffer-size properties.

## Integration Points

- `gr_udc.c` uses this header for all hardware programming and private object layout.
- Linux gadget core sees the embedded `usb_gadget`, `usb_ep`, and `usb_request` members.
- The GRLIB IP core consumes `struct gr_dma_desc` chains and register writes produced by the driver.
- Debugfs output inspects endpoint, request, and descriptor structures defined here.

## Risks

- `struct gr_dma_desc` must keep hardware fields first, as the comment states; moving `paddr` or `next_desc` above them would expose software fields to hardware.
- `GR_DESC_DMAADDR_MASK` and descriptor alignment assumptions must match the DMA pool creation and hardware requirements.
- Endpoint arrays are fixed at 16 per direction, while runtime counts are read from hardware. Loops must remain bounded by `nepi`/`nepo`.
- `struct gr_ep.tailbuf` is allocated for every endpoint based on `ep.maxpacket_limit`; incorrect limits can waste DMA-coherent memory or fail small OUT-buffer protection.
- EP0 status names and state transitions must stay synchronized with the C file; adding states without updating debug string handling would degrade diagnostics.

## Test and Build Signals

- This header is validated by building `gr_udc.c`; it does not define standalone code.
- Runtime validation should confirm register bit decoding in debugfs, correct endpoint count discovery, successful DMA descriptor allocation, and stable EP0 state reporting.
- Tests should include descriptor-chain creation, OUT short-packet setup flag handling, endpoint halt/wedge state, global control/status transitions, and endpoint buffer count reporting.
