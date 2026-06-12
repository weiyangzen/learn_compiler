# Research: sources/linux/drivers/usb/fotg210/fotg210-udc.h

## Purpose

`fotg210-udc.h` defines the device-controller register map, bit masks, endpoint limits, request/endpoint/controller structures, and helper macros used by `fotg210-udc.c`. It is the private hardware contract for the FOTG210 USB gadget driver.

## Important APIs and Data Structures

The header defines the endpoint and FIFO limits as `FOTG210_MAX_NUM_EP` (`ep0` through `ep4`) and `FOTG210_MAX_FIFO_NUM` (four non-control FIFOs). These constants bound endpoint allocation, FIFO interrupt loops, and endpoint-to-FIFO mapping.

Register offsets cover device-side control and status:

- Global interrupt mask: `FOTG210_GMIR` and `GMIR_*`.
- Device main control: `FOTG210_DMCR` and `DMCR_*` for high-speed enable, chip enable, software reset, suspend, global interrupt enable, half-speed, and remote wakeup capability.
- Address/test/PHY/control FIFO status: `FOTG210_DAR`, `FOTG210_DTR`, `FOTG210_PHYTMSR`, and `FOTG210_DCFESR`.
- Interrupt group masks and sources: `FOTG210_DMIGR`, `FOTG210_DMISGR0`, `FOTG210_DMISGR1`, `FOTG210_DMISGR2`, `FOTG210_DIGR`, `FOTG210_DISGR0`, `FOTG210_DISGR1`, and `FOTG210_DISGR2`.
- Zero-length packet registers: `FOTG210_RX0BYTE` and `FOTG210_TX0BYTE`.
- Endpoint max-packet registers: `FOTG210_INEPMPSR(ep)` and `FOTG210_OUTEPMPSR(ep)`.
- FIFO mapping/configuration and byte-count registers: `FOTG210_EPMAP`, `FOTG210_FIFOMAP`, `FOTG210_FIFOCF`, and `FOTG210_FIBCR(fifo)`.
- DMA registers: `FOTG210_DMATFNR`, `FOTG210_DMACPSR1`, `FOTG210_DMACPSR2`, and `FOTG210_CXPORT`.

The request wrapper `struct fotg210_request` embeds `struct usb_request` and adds a queue node. `struct fotg210_ep` embeds `struct usb_ep`, points back to `struct fotg210_udc`, stores the per-endpoint request queue, stall/wedge/DMA flags, endpoint number, type, direction, max packet size, and current descriptor. `struct fotg210_udc` stores the lock, MMIO base, IRQ trigger value, device and parent FOTG210 pointers, optional PHY, gadget object, bound gadget driver, endpoint array, internal EP0 request/data/direction, and re-enumeration flag.

The `gadget_to_fotg210()` macro converts from `struct usb_gadget` to containing `struct fotg210_udc`.

## Control Flow

The header's register definitions directly drive the UDC control flow implemented in `fotg210-udc.c`. Probe initializes endpoint structures according to the endpoint constants, then `fotg210_init()` writes mask and reset registers defined here. Gadget start sets `DMCR_CHIP_EN` and `DMCR_GLINT_EN`. Endpoint enable uses `FOTG210_FIFOMAP`, `FOTG210_EPMAP`, `FOTG210_FIFOCF`, and endpoint MPS registers to map logical endpoints onto hardware FIFOs.

Request queueing and interrupt handlers use the interrupt-mask and interrupt-status macros. Group 0 bits identify EP0 setup, IN, OUT, command-end, abort, and failure events. Group 1 bits identify FIFO IN, OUT, and short-packet events for non-control endpoints. Group 2 bits identify DMA completion/error, zero-length packet events, ISO sequence problems, reset, suspend, and resume.

DMA control flow uses `DMATFNR_ACC_*` to select the target FIFO or control FIFO, `DMACPSR1_DMA_LEN()`, `DMACPSR1_DMA_TYPE()`, and `DMACPSR1_DMA_START` to start a transfer, `DMACPSR1_DMA_ABORT` to abort on reset/error, and `DMATFNR_DISDMA` to disable DMA.

Control endpoint flow uses `DCFESR_CX_DONE`, `DCFESR_CX_STL`, `DCFESR_CX_CLR`, `FOTG210_CXPORT`, and `DAR_AFT_CONF` to acknowledge, stall, clear, read setup data, and mark configured device state.

## Dependencies

The header includes `linux/kernel.h` and assumes kernel USB gadget types are available to users of the structures. It is consumed by `fotg210-udc.c`, which includes the full gadget, PHY, DMA, and platform headers.

The register layout is tied to the FOTG210 hardware specification. It also overlaps the shared FOTG210 global interrupt mask register concept used by the host-side header, although the offsets differ between host and device maps as seen by their respective structures and macros.

## Integration Points

`fotg210-udc.c` consumes every major section of this header. Endpoint setup relies on the FIFO mapping macros. DMA paths rely on the DMA target and parameter macros. Interrupt handlers use the group and source bit definitions. Gadget core operations manipulate `struct fotg210_ep` and `struct fotg210_request`.

The parent integration point is the shared `struct fotg210` stored in `struct fotg210_udc`. The UDC header does not define the parent object; it is connected by including `fotg210.h` in the C file.

USB PHY and OTG integration is represented by `struct usb_phy *phy` in `struct fotg210_udc`; the notifier and VBUS control logic live in the C file.

## Risks

The header is register-mask heavy, so small bit-shift mistakes have broad runtime impact. Macros such as `EPMAP_FIFONO()`, `FIFOMAP_EPNO()`, `FIFOCF_TYPE()`, and interrupt FIFO bit macros combine endpoint numbers, FIFO numbers, and directions with shift arithmetic. Off-by-one usage is easy because logical endpoints are numbered from one for non-control endpoints while FIFOs are zero-based.

`FOTG210_MAX_FIFO_NUM` is four while the comment says `fifo0...fifo4`, which suggests ambiguity between the control FIFO and non-control FIFOs. The C file loops over four FIFO indexes and maps EP1 through EP4 to FIFO0 through FIFO3, so future changes must preserve that interpretation.

Some register macros support endpoints up to EP8 for zero-byte packet registers, but the driver allocates only EP0 through EP4. Code using the broader bit definitions must not assume the driver can service all advertised hardware endpoints.

The data structures expose flags such as `use_dma`, `irq_trigger`, and `reenum` that are not central in the current C file. These may be remnants or hooks for future behavior, and changes should avoid treating them as fully implemented without verifying users.

## Test and Build Signals

Build signals include successful compilation of the UDC C file and no missing structure definitions for gadget, PHY, or endpoint types. Because this header is mostly macros and structures, build success catches syntax but not hardware correctness.

Runtime signals include successful controller reset, endpoint enable writing coherent FIFO maps, EP0 setup handling, FIFO interrupt handling, and DMA completion. Hardware tests should exercise all EP1-EP4 direction combinations, stall/wedge bits, FIFO reset, zero-length packet status bits, DMA abort, and USB reset/suspend/resume sources.
