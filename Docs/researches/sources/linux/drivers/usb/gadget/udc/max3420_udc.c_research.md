# Research: sources/linux/drivers/usb/gadget/udc/max3420_udc.c

## Purpose

This file implements a Linux USB gadget UDC driver for Maxim MAX3420/MAX3421 device-mode controllers attached over SPI. It registers an SPI driver named `max3420-udc`, exposes four endpoints, runs controller work from a kernel thread, and uses SPI register/FIFO transactions to handle setup packets, endpoint data, stalls, VBUS state, suspend, reset, and remote wakeup.

Unlike MMIO UDC drivers, this driver defers nearly all hardware access to a serialized SPI thread protected by `spi_bus_mutex`.

## Important APIs/Data Structures

- `struct max3420_udc` is the controller state. It embeds `struct usb_gadget`, endpoint array, bound gadget driver, SPI worker thread, remote-wakeup/self-powered/VBUS/softconnect flags, last setup packet, SPI mutex, EP0 internal request storage, SPI device pointer, device pointer, spinlock, suspend flag, EP0 buffer, and controller todo bits.
- `struct max3420_ep` wraps `struct usb_ep` and tracks per-endpoint request queue, name, maxpacket, spinlock, halted state, todo bits, endpoint id, and controller back-pointer.
- `struct max3420_req` wraps `struct usb_request` with a queue node and endpoint back-pointer.
- Register constants cover endpoint FIFOs/counts, setup FIFO, endpoint stall/toggle control, endpoint and USB IRQ status/enable, USB control, CPU interrupt control, pin control, revision, address, and host-mode registers.
- Todo bitfields encode deferred operations: IRQ re-enable, remote wakeup, connect/disconnect start/stop, endpoint enable/disable, and stall/unstall.
- SPI helpers include `spi_rd8`, `spi_wr8`, `spi_rd_buf`, `spi_wr_buf`, and ACK variants used to combine register access with MAX3420 status acknowledgement.
- `max3420_ep_ops` implements endpoint enable, disable, request allocation/free, queue, dequeue, and halt.
- `max3420_udc_ops` implements UDC start/stop and gadget wakeup.

## Control Flow

Probe rejects half-duplex SPI controllers, configures SPI mode 3 with 8 bits per word, allocates UDC state, initializes gadget fields and endpoint objects, performs an initial SPI register read/write, registers the gadget, requests the main UDC IRQ, creates the SPI worker thread, and then either treats the design as self-powered when no VBUS IRQ exists or requests a separate VBUS IRQ.

Endpoint initialization creates EP0 as bidirectional control with 64-byte packets. EP1 is bulk OUT, and EP2/EP3 are bulk IN. Non-EP0 endpoints are added to the gadget endpoint list.

`max3420_udc_start` binds the gadget driver, marks full-speed operation, records self-powered state, enables softconnect, sets `UDC_START`, and wakes the SPI thread. `max3420_udc_stop` clears the driver, marks speed unknown, clears softconnect, schedules stop work, and wakes the thread.

`max3420_thread` is the main hardware executor. It sleeps with IRQ re-enable handling when idle, locks the SPI bus, skips work when VBUS or softconnect is inactive, then processes start/stop, pending IRQs, remote wakeup, EP0 IN drain, endpoint enable/disable, and endpoint stall/unstall todo state. It loops immediately when a hardware action reports progress.

The main IRQ handler disables the SPI IRQ and sets `ENABLE_IRQ`, then wakes the worker. The worker later re-enables the IRQ after going idle. The VBUS IRQ toggles `vbus_active`, notifies the UDC core, updates gadget state, schedules start/stop, and wakes the worker.

`__max3420_start` delays for power stability, enables full-duplex SPI, resets the chip, polls oscillator-ready status, gates connect on VBUS, enables USB reset/VBUS IRQs, enables EP0 IRQs, and enables CPU interrupt output. `__max3420_stop` nukes non-control requests, disables CPU IRQ output, and powers down or host-oscillator-gates the chip depending on self-powered state.

Setup handling reads the setup FIFO, caches the request, handles standard GET_STATUS, SET_ADDRESS, SET_FEATURE, and CLEAR_FEATURE where possible, and delegates other requests to the gadget driver's `setup` callback. Data movement is handled by `max3420_do_data`, which writes IN packet bytes to the matching endpoint FIFO and byte-count register or reads OUT byte-count/FIFO data, updates `actual`, completes on short/complete transfer, ACKs EP0 control status when needed, and invokes the request completion callback.

## Dependencies

- Linux SPI framework and a full-duplex SPI controller.
- Linux USB gadget core for gadget registration, endpoint operations, VBUS notification, gadget state, and setup delegation.
- Device tree interrupt names: `udc` for the controller IRQ and optional `vbus` for bus-powered designs.
- Kernel kthread, mutex, spinlock, interrupt, GPIO consumer include, delay, bitfield, and OF APIs.
- MAX3420/MAX3421 register protocol, including ACKSTAT behavior and endpoint IRQ meanings.

## Integration Points

- OF compatible strings: `maxim,max3420-udc` and `maxim,max3421-udc`.
- Registers as an SPI driver with `module_spi_driver(max3420_driver)`.
- Exposes gadget name `max3420-udc` and full-speed max speed.
- EP layout is fixed: EP0 control, EP1 bulk OUT, EP2 bulk IN, EP3 bulk IN.
- VBUS integration uses an optional named IRQ. Without it, the driver assumes a self-powered design and reports powered state immediately.
- Gadget drivers interact through standard `usb_ep_ops`, UDC start/stop, setup callbacks, and request completion callbacks.

## Risks

- Hardware access is serialized through a worker thread, so endpoint operations only set todo bits and wake the thread. Lost wakeups or thread startup/teardown mistakes can leave hardware state stale.
- The main IRQ is disabled in the hard IRQ path and re-enabled by the worker only after idle scheduling. Error paths in the worker can affect interrupt liveness.
- Setup packet endianness handling assigns `cpu_to_le16` to fields that were read from wire-format memory; changes should be checked carefully on big-endian systems.
- Request completion calls happen outside endpoint queue locks in some paths, but the SPI thread and endpoint operations share queue state through spinlocks. Locking changes need care.
- `max3420_getstatus` delegates interface-recipient GET_STATUS to the gadget driver while handling other recipients internally; failure handling stalls EP0.
- The fixed endpoint direction model must match hardware and gadget function expectations. EP1 cannot be used as IN, and EP2/EP3 cannot be used as OUT.
- The start path polls oscillator readiness indefinitely with `cond_resched`; failed hardware could stall progress without a timeout.

## Test/Build Signals

- Builds as an SPI UDC module through `module_spi_driver(max3420_driver)` with GPL metadata.
- Compile coverage requires USB gadget, SPI, OF IRQ, kthread, and bitfield APIs.
- Probe success requires full-duplex SPI support, successful `spi_setup`, gadget registration, a valid named `udc` IRQ, successful worker thread creation, and either a usable named `vbus` IRQ or self-powered fallback.
- Runtime smoke tests should cover chip reset/oscillator readiness, EP0 enumeration, standard setup requests, descriptor/configuration delegation, bulk OUT on EP1, bulk IN on EP2/EP3, endpoint stalls and unstalls, VBUS plug/unplug, suspend/resume IRQs, remote wakeup, and IRQ disable/re-enable behavior under sustained traffic.
