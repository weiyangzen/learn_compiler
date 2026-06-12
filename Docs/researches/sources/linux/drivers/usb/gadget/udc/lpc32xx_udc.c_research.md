# Research: sources/linux/drivers/usb/gadget/udc/lpc32xx_udc.c

## Purpose

This file implements the Linux USB gadget UDC driver for the NXP/Philips LPC32xx USB device controller. It registers a platform UDC named `lpc32xx_udc`, exposes 16 logical gadget endpoints, manages the LPC32xx USB protocol engine, and coordinates an external ISP1301/STOTG04-style transceiver over I2C for VBUS, pullup, and power behavior.

EP0 is handled through FIFO access and explicit setup-state tracking. Non-control endpoints are realized as hardware endpoint pairs and use the controller's DMA descriptor mechanism through a UDCA table.

## Important APIs/Data Structures

- `struct lpc32xx_udc` is the central controller object. It embeds `struct usb_gadget`, tracks the bound `usb_gadget_driver`, platform resources, MMIO base, four IRQs, USB clock, I2C transceiver client, DMA descriptor pool, UDCA memory, endpoint array, VBUS/pullup state, deferred work, EP0 state, and endpoint-disable synchronization.
- `struct lpc32xx_ep` wraps `struct usb_ep` and records queue state, logical endpoint number, hardware endpoint base/current number, direction, type, max packet size, pending request state, and wedge state.
- `struct lpc32xx_request` wraps `struct usb_request` with a queue node, DMA descriptor pointer, mapping flag, and delayed ZLP flag.
- `struct lpc32xx_usbd_dd_gad` models the controller DMA descriptor and includes physical/self addresses plus isochronous packet status storage.
- `struct lpc32xx_usbd_cfg` contains board/transceiver callbacks for connection, suspend, and remote wakeup events.
- `lpc32xx_ep_ops` implements gadget endpoint operations: enable, disable, request allocation/free, queue, dequeue, halt, and wedge.
- `lpc32xx_udc_ops` implements gadget operations: get frame, wakeup, set self-powered, VBUS session, pullup, UDC start, and UDC stop.
- MMIO helpers are register offset macros such as `USBD_DEVINTST`, `USBD_CMDCODE`, `USBD_EPINTST`, `USBD_UDCAH`, and DMA interrupt status/clear registers.

## Control Flow

Probe clones `controller_template`, wires endpoint back-pointers, obtains the ISP1301 client from the device tree `transceiver` phandle, sets DMA masks, maps the controller registers, enables the USB slave clock, configures the transceiver, allocates coherent UDCA memory and a DMA descriptor pool, disables/reinitializes the controller, requests low-priority, high-priority, DMA, and transceiver IRQs, and finally calls `usb_add_gadget_udc`.

Driver binding enters through `lpc32xx_start`. It validates the gadget driver, stores it, marks the UDC enabled, samples VBUS through `vbus_work`, and enables transceiver VBUS change interrupts. `lpc32xx_stop` disables those interrupts, stops active transfers, waits for endpoint disables, turns off the clock, and clears the bound driver.

VBUS changes are reported by the transceiver IRQ into `vbus_work`, which reads ISP1301 interrupt source state and calls `lpc32xx_vbus_session` on transitions. A VBUS-active session enables clocks, initializes the device controller, and asserts the pullup if a gadget driver is present. Loss of session stops activity and eventually disables clocks.

Endpoint enable validates descriptors, derives direction and hardware endpoint number from the logical endpoint base, realizes the endpoint in hardware, clears buffers/stalls, disables DMA, clears DMA status, and increments the enabled endpoint count. Endpoint queueing maps non-EP0 requests for DMA, allocates a descriptor, fills `dd_setup`, links the descriptor into UDCA, and enables endpoint DMA. EP0 queueing drives FIFO transfers immediately according to `WAIT_FOR_SETUP`, `DATA_IN`, and `DATA_OUT`.

The high-priority IRQ handles endpoint interrupts. EP0 OUT detects setup packets and calls `udc_handle_ep0_setup`; EP0 IN continues control reads. Non-EP0 endpoint interrupts are mostly used for delayed ZLP handling after DMA. The DMA IRQ checks EOT, not-serviced, and system-error status and completes or aborts non-control requests. The low-priority IRQ handles device status changes such as reset, connection, suspend/resume, and protocol errors.

Control setup handling directly services standard requests for clear/set feature, set address, and get status. Other setup requests are delegated to the bound gadget driver's `setup` callback. SET_CONFIGURATION also toggles controller configured mode and NAK behavior after the class driver has realized endpoints.

## Dependencies

- Linux USB gadget core: `struct usb_gadget`, `struct usb_ep`, `usb_add_gadget_udc`, request mapping/unmapping, and `usb_gadget_giveback_request`.
- Platform driver infrastructure for memory, IRQ, suspend/resume, shutdown, and OF matching.
- LPC32xx register definitions encoded in this file as MMIO offsets and protocol-engine command/data macros.
- I2C SMBus access to an ISP1301-compatible transceiver via `linux/usb/isp1301.h`.
- DMA coherent allocation and `dma_pool` for UDCA and endpoint descriptors.
- Linux clock framework for the USB slave clock.
- Optional debugfs support under `CONFIG_USB_GADGET_DEBUG_FILES`.

## Integration Points

- Device tree compatible string: `nxp,lpc3220-udc`.
- Requires a `transceiver` phandle that resolves to an ISP1301 I2C client.
- Registers as a platform driver with alias `platform:lpc32xx_udc`.
- Exposes endpoint names from `controller_template`, including `ep0`, interrupt endpoints, bulk endpoints, and isochronous endpoints.
- Binds to composite/function gadget drivers through `usb_add_gadget_udc` and the gadget driver's `setup` and `disconnect` callbacks.
- Uses four IRQ resources: low priority USB, high priority USB endpoint, USB device DMA, and external transceiver/VBUS.
- Board callbacks in `lpc32xx_usbddata` are placeholders but remain integration hooks for connection, suspend, and remote-wakeup policy.

## Risks

- Slow I2C transceiver operations are deferred for pullup/power changes, so ordering with clock, VBUS, and disconnect state is important.
- EP0 state is manually tracked; unexpected endpoint status or setup interruptions can nuke active control requests.
- Non-control request queueing allocates one DMA descriptor per request. Allocation failure after request mapping returns `-ENOMEM`; changes must preserve mapping cleanup to avoid leaks.
- DMA completion relies on hardware-updated descriptor status and UDCA entries. Incorrect endpoint realization or stale descriptor pointers can complete the wrong transfer.
- ZLP handling has a delayed path when endpoint buffers are full; interrupt masking and `send_zlp` semantics are easy to regress.
- Suspend/resume code manipulates both logical `clocked` state and actual clock enables, so double-disable or missed re-enable bugs are possible.
- The driver assumes full-speed operation and returns `-ENOTSUPP` for gadget wakeup even though remote-wakeup feature bits are tracked.

## Test/Build Signals

- Builds as a platform UDC module through `module_platform_driver(lpc32xx_udc_driver)`.
- Module metadata: description `LPC32XX udc driver`, alias `platform:lpc32xx_udc`, GPL license.
- Compile coverage depends on USB gadget, platform, I2C, DMA, clock, and OF support. Debug report paths additionally depend on `CONFIG_USB_GADGET_DEBUG_FILES`.
- Runtime smoke signals include successful probe messages for the ISP1301 address/version and driver version, successful `usb_add_gadget_udc`, VBUS transitions, EP0 enumeration, and DMA EOT interrupts on non-control transfers.
- Hardware validation should include bus reset, SET_ADDRESS, SET_CONFIGURATION, EP halt/clear-halt, short packets, ZLP IN transfers, VBUS removal during active requests, and suspend/resume.
