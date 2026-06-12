# Research: sources/linux/drivers/usb/gadget/udc/goku_udc.h

## Purpose

This header defines the Toshiba TC86C001 "Goku-S" UDC register map, register bit fields, endpoint/request/controller private structures, EP0 state enum, and logging helpers used by `goku_udc.c`. It is the complete local hardware description for the PCI BAR0 MMIO space consumed by the Goku gadget driver.

## Important APIs and Data Structures

- `struct goku_udc_regs` maps BAR0 registers, including interrupt status/enable, DMA master control and addresses, power detect, endpoint FIFOs/mode/status/size registers, setup-packet fields, dataset/state/EOP/command registers, standard request mode registers, address/status controls, and hardware descriptor memory.
- Interrupt masks include device-wide events (`INT_PWRDETECT`, `INT_SYSERROR`, `INT_USBRESET`, `INT_SUSPEND`), EP0 events, endpoint dataset/NAK events, SOF/error events, and DMA completion/timeout events.
- DMA control masks define read/write enable, reset, timeout, EOP behavior, and endpoint wiring assumptions through `UDC_MSTWR_ENDPOINT` and `UDC_MSTRD_ENDPOINT`.
- Endpoint status and command macros define hardware states, FIFO-disable/stage-error flags, dataset buffer bits, USB state bits, and command opcodes.
- `struct goku_ep` embeds `struct usb_ep`, endpoint number/direction/DMA/stopped state, request queue, and cached MMIO pointers for FIFO, mode, and status registers.
- `struct goku_request` embeds `struct usb_request` and list linkage.
- `enum ep0state` captures EP0 connection, idle, data, status, stall, and suspend states.
- `struct goku_udc` embeds `struct usb_gadget`, a lock, four endpoints, gadget driver pointer, EP0/controller flags, PCI device, register pointer, interrupt enable shadow, and IRQ statistics.

## Control Flow

The header supports a driver model with four endpoints: EP0 for control and EP1-EP3 for bulk/interrupt data. Endpoint data paths are selected through the per-endpoint `is_in` and `dma` flags, while queues are maintained in `goku_ep.queue`. EP0 progression is represented by `enum ep0state`, allowing the C file to reject register access while suspended and distinguish setup, data, status, and stall phases.

The register layout gives the C file direct access to setup packet fields as eight separate register values. Standard request mode bits let the driver choose which standard Chapter 9 requests are handled by hardware and which are delegated or handled in software. The command register macros drive endpoint reset, stall, FIFO state, and descriptor initialization.

## Dependencies

- The header expects Linux USB gadget types to be visible before use because it embeds `struct usb_ep`, `struct usb_request`, `struct usb_gadget`, and `struct usb_gadget_driver`.
- The C file includes the required kernel and USB headers before including this header.
- Register access is performed with `readl()`/`writel()` in `goku_udc.c`; this header only defines offsets and bit meanings.
- The packed register structure depends on matching the PCI BAR0 hardware layout exactly.

## Integration Points

- `goku_udc.c` uses every private structure and most register macros to implement probe, endpoint configuration, request queueing, EP0 handling, and IRQ service.
- Linux gadget core interacts with the embedded endpoint, request, and gadget objects.
- PCI integration stores `struct pci_dev` and MMIO pointer in `struct goku_udc`.
- Debug macros route messages through `printk()` with PCI device identity.

## Risks

- `struct goku_udc_regs` is marked packed and mirrors hardware offsets; changing fields, reserved sizes, or packing would corrupt MMIO access.
- DMA endpoint constants assume a specific `dma_master` connection setting. If hardware wiring differs, DMA direction and endpoint selection can be wrong.
- Many hardware limitations are encoded as constants: max FIFO size 64, EP0 max 8, descriptor RAM length 0x80, and only four endpoints.
- Request `mapped` exists in `struct goku_request` but the C file uses endpoint DMA state and gadget mapping helpers rather than this field as a central source of truth.
- Debug macros rely on `dev->pdev` being valid; using them before PCI state initialization would be unsafe.

## Test and Build Signals

- This header is validated by building `goku_udc.c`; it has no standalone target.
- Runtime sanity is visible through correct interrupt decoding, endpoint status strings in proc output, and working EP0 setup reads.
- Tests should check endpoint 1/2/3 register programming, DMA read/write register updates, power detect transitions, and standard request mode behavior.
