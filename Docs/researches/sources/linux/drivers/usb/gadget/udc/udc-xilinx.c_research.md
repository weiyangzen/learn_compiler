# Research: sources/linux/drivers/usb/gadget/udc/udc-xilinx.c

## Purpose
This file implements the Xilinx USB2 device-controller driver for the Linux USB gadget framework. It exposes a UDC with endpoint operations, gadget operations, endpoint-zero control request handling, optional built-in DMA support, interrupt-driven transfer completion, platform-device probing, endian detection, and basic system sleep support.

## Important APIs and Data Structures
- `struct xusb_udc` is the controller instance: it embeds `struct usb_gadget`, endpoint array, bound gadget driver, current setup packet, dummy status request, MMIO base, spinlock, DMA flag, clock, and endian-specific read/write callbacks.
- `struct xusb_ep` models each endpoint, including `struct usb_ep`, request queue, endpoint descriptor, endpoint register offset, DPRAM base, ping-pong buffer readiness, direction, type, and max packet state.
- `struct xusb_req` wraps `struct usb_request` with a queue node and owning endpoint pointer.
- `xusb_ep0_ops` and `xusb_ep_ops` implement `usb_ep_ops` for endpoint zero and non-control endpoints.
- `xusb_udc_ops` implements gadget operations: `get_frame`, `wakeup`, `pullup`, `udc_start`, and `udc_stop`.
- Register constants define endpoint config space, control/status/interrupt registers, DMA registers, endpoint buffer completion bits, and endpoint stall/data-toggle/valid bits.

## Control Flow
- Probe allocates the UDC, a reusable dummy request and status buffer, maps registers, requests IRQ, detects optional built-in DMA from `xlnx,has-builtin-dma`, configures the gadget, obtains/enables `s_axi_aclk`, detects register endianness by writing `USB_TEST_J`, initializes endpoints, registers the gadget UDC, enables interrupts, and stores driver data.
- `xudc_start()` binds a gadget driver, sets gadget speed to the driver's max speed, enables endpoint zero with a control descriptor, clears address and remote-wakeup state, and leaves traffic controlled by pullup.
- Endpoint enable validates descriptor type/maxpacket, configures endpoint direction/type/DPRAM/maxpacket, marks endpoint valid, enables buffer-completion interrupts, and pre-arms OUT endpoint ping-pong buffers.
- Non-control queuing maps DMA when enabled, immediately starts a transfer if the endpoint queue is empty, and otherwise appends to the queue.
- IN transfers use `xudc_write_fifo()` to fill a free ping-pong buffer and mark buffer-ready; OUT transfers use `xudc_read_fifo()` to copy or DMA data out of DPRAM and complete on full request or short packet.
- Endpoint zero setup handling reads the setup packet from DPRAM, clears prior ep0 requests, handles standard GET_STATUS/SET_ADDRESS/SET_FEATURE/CLEAR_FEATURE internally when possible, and delegates other requests to the gadget driver's `setup()` callback.
- The IRQ handler disables event interrupts while reading status, dispatches reset/suspend/resume/disconnect events, re-enables event interrupts on buffer completion, services ep0 setup/FIFO events, and iterates non-control endpoint buffer completions.
- Remove unregisters the gadget UDC and disables the clock; sleep suspend clears USB ready, notifies the gadget driver, and disables the clock, while resume re-enables the clock and USB ready.

## Dependencies
- Depends on Linux platform-device, OF, clock, IRQ, MMIO, DMA mapping, and USB gadget APIs.
- Device-tree match is `xlnx,usb2-device-4.00.a`; optional properties include `xlnx,has-builtin-dma` and clock `s_axi_aclk`.
- Uses `usb_add_gadget_udc()` and `usb_del_gadget_udc()` to integrate with the gadget UDC core.
- Uses Chapter 9 definitions for standard requests, test mode, endpoint features, and descriptor fields.

## Integration Points
- Gadget function/composite drivers bind through the UDC core and call the endpoint operations implemented here.
- Hardware endpoint interrupts drive queued `usb_request` completion callbacks, with callbacks invoked after dropping `udc->lock`.
- Standard ep0 requests handled internally interact with gadget framework state: address setting is deferred to status phase, remote wakeup controls `xudc_wakeup()`, and test mode is written after status completion.
- Optional DMA mode integrates with gadget DMA mapping helpers and controller DMA registers; non-DMA mode uses `memcpy_toio()` between request buffers and endpoint DPRAM.
- Platform PM integrates with gadget-driver suspend notifications and clock control.

## Risks
- Some non-DMA OUT paths use `memcpy_toio()` with the request buffer as the I/O destination, which is unusual for reads from MMIO/DPRAM and should be validated carefully against architecture semantics.
- Endpoint ping-pong buffer state is central to correctness; missed buffer-completion bits can leave queues stalled with both buffers marked busy.
- The DMA path uses `virt_to_phys()` on MMIO-derived endpoint buffer addresses and must match the controller's addressing expectations.
- Endpoint-zero state is split between setup receive/transmit phase variables and queued dummy requests; malformed control sequences can expose busy or empty-queue assumptions.
- Interrupt handling calls gadget-driver callbacks indirectly after dropping the spinlock; queue state must remain consistent across completion callbacks.
- Endianness detection writes the test-mode register during probe and assumes a readback mismatch means little-endian access is required.
- `udc->dev` is assigned after `usb_add_gadget_udc()`, but some earlier error/debug paths use `pdev->dev`; later runtime paths depend on `udc->dev` being set.

## Test and Build Signals
- Compile coverage comes from the Xilinx UDC Kconfig entry outside this subset and requires gadget framework support.
- Probe should bind a matching OF platform device, enable the optional clock, detect endian mode, and create a UDC visible to gadget drivers.
- Enumeration tests should cover standard control requests, address assignment, GET_STATUS for device/interface/endpoint, stall/unstall, remote wakeup, and test mode.
- Data tests should exercise IN and OUT bulk/interrupt/iso endpoints with one-packet, multi-packet, short-packet, zero-length, overflow, DMA-enabled, and DMA-disabled transfers.
- IRQ and PM tests should cover reset, suspend, resume, disconnect, system sleep, and transfer cancellation through dequeue/disable.
