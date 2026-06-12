# Research: sources/linux/drivers/usb/fotg210/fotg210-udc.c

## Purpose

`fotg210-udc.c` implements the USB device-controller side of the Faraday FOTG210 OTG block. It registers a Linux USB gadget controller, exposes endpoint operations, handles setup packets and standard control requests, moves data through the controller DMA engine, handles device/FIFO interrupts, and integrates VBUS events with an optional USB PHY. The driver comments state that it supports bulk transfer so far, although endpoint capabilities are advertised more broadly.

## Important APIs and Data Structures

The exported platform integration entry points are `fotg210_udc_probe()` and `fotg210_udc_remove()`, declared in `fotg210.h` and compiled when `CONFIG_USB_FOTG210_UDC` is enabled.

The main runtime object is `struct fotg210_udc` from `fotg210-udc.h`. It stores the controller MMIO base, spinlock, parent `struct device`, shared `struct fotg210`, optional `struct usb_phy`, `struct usb_gadget`, bound `struct usb_gadget_driver`, endpoint array, an internal EP0 request, EP0 response storage, and re-enumeration state.

Endpoint state lives in `struct fotg210_ep`, which wraps `struct usb_ep`, request queue, endpoint number/type/direction, stall and wedge bits, DMA-use flag, max packet size, and descriptor pointer. `struct fotg210_request` wraps `struct usb_request` with a queue node.

The gadget core integration is split between `fotg210_ep_ops` and `fotg210_gadget_ops`. Endpoint ops implement `.enable`, `.disable`, `.alloc_request`, `.free_request`, `.queue`, `.dequeue`, `.set_halt`, `.set_wedge`, and `.fifo_flush`. Gadget ops implement `.udc_start`, `.udc_stop`, and `.vbus_session`.

Important internal routines include:

- Endpoint configuration: `fotg210_config_ep()`, `fotg210_fifo_ep_mapping()`, `fotg210_set_fifo_dir()`, `fotg210_set_tfrtype()`, and `fotg210_set_mps()`.
- Request completion and queueing: `fotg210_done()`, `fotg210_ep_queue()`, `fotg210_ep_dequeue()`, and `fotg210_ep0_queue()`.
- DMA: `fotg210_enable_dma()`, `fotg210_disable_dma()`, `fotg210_wait_dma_done()`, and `fotg210_start_dma()`.
- Control endpoint handling: `fotg210_rdsetupp()`, `fotg210_setup_packet()`, `fotg210_get_status()`, `fotg210_set_address()`, `fotg210_set_feature()`, `fotg210_clear_feature()`, `fotg210_ep0in()`, and `fotg210_ep0out()`.
- Interrupt handling: `fotg210_irq()`, `fotg210_in_fifo_handler()`, and `fotg210_out_fifo_handler()`.

## Control Flow

Probe starts in `fotg210_udc_probe()`. It obtains the platform IRQ, allocates `struct fotg210_udc`, stores device and shared-controller pointers, tries to acquire a USB PHY from the `usb-phy` phandle, allocates five endpoint objects, maps `fotg210->reg` to the shared `fotg->base`, initializes the lock, binds platform drvdata, sets up `struct usb_gadget`, initializes endpoint lists and capabilities, allocates the internal EP0 request, resets and masks the device controller with `fotg210_init()`, disables unplug detection, requests the shared IRQ, registers a PHY notifier if present, and finally calls `usb_add_gadget_udc()`.

Gadget binding enters `fotg210_udc_start()`. It stores the gadget driver, propagates the OF node, sets speed unknown, optionally binds the gadget to the PHY OTG object, enables the chip with `DMCR_CHIP_EN`, and enables device global interrupts with `DMCR_GLINT_EN`. Unbinding enters `fotg210_udc_stop()`, which disconnects from the PHY if present or otherwise reinitializes hardware, clears the driver pointer, and resets gadget speed.

Endpoint enable takes a USB endpoint descriptor, extracts endpoint number, transfer type, direction, and max packet size, then writes FOTG210 FIFO direction, transfer type, MPS, FIFO-to-endpoint mapping, and endpoint-to-FIFO mapping registers. Endpoint queueing adds the request to the endpoint queue under the UDC lock. EP0 requests are handled immediately for zero-length or IN DMA; OUT EP0 requests enable the control OUT interrupt. Non-EP0 queues enable FIFO interrupts when a previously empty queue receives work and the endpoint is not stalled.

DMA transfer flow is synchronous inside `fotg210_start_dma()`. The driver chooses a buffer and length based on endpoint number and direction, maps the buffer, writes DMA length/direction/target FIFO/address registers, enables DMA completion/error interrupts, starts DMA, busy-waits in `fotg210_wait_dma_done()` until completion/reset/error, disables DMA, updates `req->actual`, and unmaps the buffer. For OUT non-EP0 requests, the read length is capped by FIFO byte count and remaining request length. For EP0, transfers are limited to the EP0 max packet when needed.

Setup handling starts from a group-0 setup interrupt in `fotg210_irq()`. `fotg210_setup_packet()` reads eight setup bytes from the control FIFO, sets EP0 direction, initializes gadget speed from `DMCR_HS_EN` if unknown, handles common standard requests locally, and returns whether the request should be delegated to the bound gadget driver. Standard `GET_STATUS`, `CLEAR_FEATURE`, `SET_FEATURE`, `SET_ADDRESS`, and `SET_CONFIGURATION` are partially handled in-driver; other standard or class/vendor requests are passed to `driver->setup()`.

Interrupt handling reads interrupt group status from `FOTG210_DIGR`, masks disabled groups through `FOTG210_DMIGR`, and then processes group 2 device/DMA/reset events, group 0 control endpoint events, and group 1 FIFO events. Reset notifies the gadget core with `usb_gadget_udc_reset()`. FIFO IN interrupts DMA and complete the next queued IN request. FIFO OUT or short-packet interrupts DMA available data and complete when the request is full or a short packet arrived.

Remove unregisters the gadget UDC, unregisters and releases the PHY, unmaps the register base, frees the IRQ, frees the EP0 request and endpoint objects, and frees `struct fotg210_udc`.

## Dependencies

The file depends on Linux gadget APIs (`usb_add_gadget_udc`, `usb_del_gadget_udc`, `usb_gadget_giveback_request`, `usb_gadget_udc_reset`, `usb_ep_set_maxpacket_limit`), USB chapter 9 definitions, platform IRQ APIs, MMIO helpers, DMA mapping APIs, optional USB PHY/OTG APIs, and kernel list/spinlock primitives.

It includes `fotg210.h` for the shared controller object and `fotg210-udc.h` for device-side registers, bits, and private structures. It shares the same base address and IRQ resource as the host side through the parent platform device, so the parent must ensure only compatible roles are active.

## Integration Points

The parent FOTG210 integration driver calls `fotg210_udc_probe()` and `fotg210_udc_remove()` when device mode is enabled. The Linux gadget framework sees the driver as a UDC named `fotg210_udc`, with EP0 plus EP1 through EP4 in `gadget.ep_list`.

Optional PHY integration is through `devm_usb_get_phy_by_phandle()`, `usb_phy_init()`, `otg_set_peripheral()`, and a notifier that converts `USB_EVENT_VBUS` and `USB_EVENT_NONE` into `usb_gadget_vbus_connect()` and `usb_gadget_vbus_disconnect()`. The gadget `.vbus_session` callback calls `fotg210_vbus()` in the shared core to drive or disable VBUS.

Interrupt integration is shared-IRQ style (`IRQF_SHARED`). The driver masks host and OTG interrupts in `fotg210_init()` by writing the global interrupt mask register, so it assumes ownership of device interrupt groups while active.

## Risks

`fotg210_wait_dma_done()` busy-waits in a loop until DMA completion, reset, or error. If hardware fails to report one of these conditions, the driver can spin indefinitely in interrupt or request context. There is no timeout.

`fotg210_start_dma()` unmaps every DMA mapping with `DMA_TO_DEVICE`, even for OUT transfers that were mapped with `DMA_FROM_DEVICE`. That mismatch is a correctness risk for DMA API debugging and cache maintenance on noncoherent systems.

Endpoint release resets `ep->epnum` before calling `fotg210_reset_tseq()`, which then indexes `fotg210->ep[epnum]`. For nonzero endpoints this can reset or inspect endpoint zero rather than the disabled endpoint, depending on call ordering. This is a notable state-management risk.

Several handlers assume endpoint pointers and queues exist. Group-1 FIFO interrupts call `fotg210_in_fifo_handler(fotg210->ep[fifo + 1])` and `fotg210_out_fifo_handler()` without checking for a configured endpoint or nonempty queue. Spurious or stale FIFO interrupts could dereference invalid state.

The advertised endpoint capabilities set iso, bulk, and interrupt support for nonzero endpoints, but the file-level description says only bulk transfer is supported so far. If composite functions choose unsupported transfer types, behavior may be incomplete.

Control request handling is minimal. Many standard requests are passed to the gadget driver or acknowledged without full validation, and `short_not_ok` is explicitly not handled for OUT data. EP0 sequencing depends on local DMA and CX done/stall bits and may need hardware-specific testing.

## Test and Build Signals

Build coverage requires `CONFIG_USB_FOTG210_UDC`, gadget framework support, and the parent FOTG210 driver. Compile-time signals include resolving gadget ops, USB PHY APIs, DMA mapping APIs, and register macros from `fotg210-udc.h`.

Runtime bring-up signals include successful `usb_add_gadget_udc()`, a `version 30-April-2013` log, successful binding of a gadget driver, VBUS notifier events if a PHY is present, and enumeration by a USB host.

Functional tests should cover EP0 enumeration, `GET_STATUS`, `SET_ADDRESS`, `SET_CONFIGURATION`, endpoint stall and clear-feature, bulk IN and OUT transfers on EP1-EP4, short packets and zero-length packets, gadget driver unbind, USB reset/suspend/resume interrupts, removal while requests are queued, and DMA error/reset behavior. Hardware testing is essential because register behavior, FIFO events, and DMA completion are not meaningfully validated by build-only checks.
