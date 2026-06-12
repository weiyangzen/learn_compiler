# Research: sources/linux/drivers/usb/gadget/udc/pxa27x_udc.c

## Purpose

`pxa27x_udc.c` implements a platform USB gadget UDC driver for Intel/Marvell PXA27x full-speed USB device controllers. It exposes a Linux USB gadget while working around unusual hardware constraints: endpoints must be configured before enabling the controller, and each physical endpoint is tied to one USB configuration/interface/alternate-setting tuple.

The driver uses PIO only, not DMA or double buffering. It statically defines logical USB endpoints and a larger set of physical PXA endpoints, then matches them at runtime as the active configuration/interface/altsetting changes.

## Important APIs/Data Structures

- `struct pxa_udc memory` is the statically allocated controller instance with embedded gadget, logical `udc_usb_ep[]`, and physical `pxa_ep[]` arrays.
- `struct udc_usb_ep` represents gadget-visible endpoints and caches the currently matched physical `struct pxa_ep`.
- `struct pxa_ep` represents hardware endpoints, including endpoint index, USB address/type/direction, configuration/interface/alternate tuple, FIFO size, queue, spinlock, recursion guard, enable state, stats, and optional PM save fields.
- `struct pxa27x_request` wraps `usb_request` with the submitting logical endpoint, in-use guard, and physical endpoint queue link.
- `pxa_ep_ops` implements endpoint operations: enable/disable, request allocation/free, queue/dequeue, halt, FIFO status, and FIFO flush.
- `pxa_udc_ops` implements gadget operations: get frame, remote wakeup, pullup, VBUS session, VBUS draw, UDC start, and UDC stop.
- EP0 state is managed with `WAIT_FOR_SETUP`, `SETUP_STAGE`, `IN_DATA_STAGE`, `OUT_DATA_STAGE`, `IN_STATUS_STAGE`, `OUT_STATUS_STAGE`, `STALL`, and `WAIT_ACK_SET_CONF_INTERF`.

## Control Flow

Probe starts in `pxa_udc_probe()`. It reads platform data or device-tree style GPIO/PHY inputs, maps registers, gets IRQ and clock, prepares the clock, initializes controller data, requests a shared IRQ, registers a PHY notifier when present, registers the gadget, initializes debugfs, and optionally enables the UDC when pullup, driver, and VBUS policy already allow it.

`udc_init_data()` initializes endpoint lists, EP0 mapping, endpoint locks, queue heads, enabled state, maxpacket limits, and the gadget alternate-setting quirk. `udc_enable()` enables the clock, masks interrupts, clears UDE, sets full-speed gadget state, configures all physical endpoints with `pxa_eps_setup()`, enables UDE, arms EP0 ACK control mode, waits for startup, enables reset/resume/suspend/config-change interrupts, and enables EP0 PIO interrupts. `udc_disable()` masks endpoint interrupts, clears UDE, returns EP0 to idle, marks speed unknown, disables the clock, and clears `enabled`.

Logical endpoint enable calls `pxa_ep_enable()`. It finds a matching physical endpoint with `find_pxa_ep()` based on address, direction, type, current configuration, last interface, and last alternate setting. It validates descriptor type and max packet, stores the mapping, sets `enabled`, and flushes the FIFO. Disable clears the mapping after queue checks, drains requests, disables the endpoint, and flushes.

Request queueing in `pxa_ep_queue()` validates request state, looks up the currently matched physical endpoint, rejects duplicate queueing through `req->in_use`, sets status/actual fields, adds the request under the endpoint lock, and then tries immediate progress. EP0 dispatches according to the EP0 state; non-control endpoints call `handle_ep()` unless already inside `handle_ep()` recursion.

PIO helpers `read_packet()`, `write_packet()`, `read_fifo()`, `write_fifo()`, `read_ep0_fifo()`, and `write_ep0_fifo()` transfer data between request buffers and hardware FIFOs. Completion is centralized through `req_done()` and endpoint-specific wrappers that update stats and EP0 state before calling `usb_gadget_giveback_request()`.

EP0 control handling is split between `handle_ep0()` and `handle_ep0_ctrl_req()`. On setup-active status, the driver drains stale requests, reads the SETUP packet, selects IN or OUT data state, clears setup/OUT status bits, calls the gadget driver's `setup()` callback, and stalls if unsupported. It also accounts for hardware-handled standard requests and PXA-specific timing quirks around OPC clearing and status-stage detection.

Configuration and interface change interrupts call `pxa27x_change_configuration()` and `pxa27x_change_interface()`, synthesize standard USB control requests for the gadget driver, set `WAIT_ACK_SET_CONF_INTERF`, ACK through `UDCCSR0_AREN`, and update endpoint matches when configuration changes.

`pxa_udc_irq()` reads `UDCISR0/1` and `UDCCR`, handles suspend/resume/config-change/reset special interrupts, then dispatches endpoint packet/FIFO interrupts through `irq_handle_data()`. Reset calls `stop_activity()`, marks full-speed, drains EP0, flushes control status, and returns EP0 to idle.

Remove unregisters the gadget, removes debugfs, unregisters and releases the PHY notifier, clears global state, and unprepares the clock. PM suspend saves EP0 status, disables the UDC, drops pullup, and disconnects the gadget driver; resume restores EP0 status bits, reapplies pullup, reenables if policy allows, and clears OTG pad-hold state.

## Dependencies

This file depends on platform device, IRQ, clock, GPIO descriptor, device tree, USB gadget/ch9/PHY/OTG, debugfs, list/spinlock, and PXA platform data APIs. It includes `pxa27x_udc.h` for register definitions, endpoint macros, state structures, accessors, and debug helpers.

It calls `pxa27x_clear_otgph()` during resume and relies on board data or GPIO descriptors for D+ pullup when available. It also supports a PHY notifier path for VBUS connect/disconnect.

## Integration Points

- USB gadget framework: gadget registration, endpoint operations, setup/disconnect/suspend/resume/reset callbacks, VBUS connect/disconnect notifications.
- Platform bus and OF matching: binds as `"pxa27x-udc"` and supports `"marvell,pxa270-udc"` compatible.
- PHY subsystem: optional notifier maps USB PHY VBUS events to gadget VBUS connect/disconnect calls.
- Board support: consumes `struct pxa2xx_udc_mach_info`, GPIO pullup polarity, and optional `udc_command()`.
- Debugfs: optional `udcstate`, `queues`, and `epstate` files under the gadget debug root.

## Risks

- Endpoint matching is inherently fragile because hardware associates endpoints with one configuration/interface/alternate tuple. Gadgets with multiple simultaneous interfaces or unexpected altsetting behavior can fail despite matching logical endpoint names.
- `pxa_ep_disable()` rejects endpoints with non-empty queues before calling `nuke()`, making callers responsible for ordering. Misordered disable paths can return errors and leave mappings intact.
- EP0 state intentionally deviates from USB spec purity to match hardware behavior. Small changes to OPC/SA clearing can lose SETUP packets or status-stage notifications.
- `read_packet()` casts request buffers to `u32 *` and reads longwords, so alignment assumptions deserve attention on architectures that fault or penalize unaligned access.
- Completion drops endpoint locks around gadget callbacks and supports recursive queueing; `in_handle_ep` guards some cases but reentrancy remains a key maintenance risk.
- `stop_activity()` iterates logical endpoints including EP0 through `pxa_ep_disable()`, whose normal validation rejects EP0, so reset/stop behavior should be checked carefully against current expectations.

## Test/Build Signals

- Build coverage should include the PXA27x UDC platform driver, OF and non-OF probe paths, optional debugfs, and PM.
- Runtime validation should confirm gadget registration, D+ pullup control, PHY VBUS notifier behavior, full-speed enumeration, EP0 descriptor/configuration requests, SET_CONFIGURATION and SET_INTERFACE interrupt synthesis, bulk/iso/interrupt endpoint transfers, reset recovery, and suspend/resume disconnect/reconnect behavior.
- Debugfs output provides useful live signals: active UDCCR state, endpoint queues, endpoint stats, IRQ counts, and current configuration/interface/altsetting.
