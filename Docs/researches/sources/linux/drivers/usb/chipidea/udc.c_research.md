# Research: sources/linux/drivers/usb/chipidea/udc.c

## Purpose
This file implements the ChipIdea USB device controller role for the Linux USB gadget framework. It translates gadget endpoint operations into ChipIdea queue-head and transfer-descriptor programming, handles EP0 control requests, processes device-mode interrupts, and registers the controller as a `usb_gadget` when the hardware advertises device capability.

## Important APIs/Data Structures
- `usb_ep_ops usb_ep_ops` exposes endpoint operations: enable, disable, request allocation/free, queue, dequeue, halt, wedge, and FIFO flush.
- `usb_gadget_ops usb_gadget_ops` exposes controller-level gadget operations: frame number, VBUS session, wakeup, self-powered state, pullup, VBUS draw, UDC start/stop, and endpoint matching.
- `struct ci_hw_ep` instances in `ci->ci_hw_ep[]` are initialized by `init_eps()` with endpoint names, queue-head DMA memory, capabilities, and EP0 shorthands.
- `struct ci_hw_req` wraps `struct usb_request` and owns a list of `struct td_node` transfer descriptors.
- Hardware helpers such as `hw_ep_prime()`, `hw_ep_flush()`, `hw_ep_enable()`, `hw_ep_set_halt()`, `hw_usb_reset()`, and `hw_device_state()` centralize register manipulation.
- EP0 descriptors `ctrl_endpt_out_desc` and `ctrl_endpt_in_desc` configure the fixed control endpoint max packet size.

## Control Flow
Initialization starts in `ci_hdrc_gadget_init()`, which checks device capability, allocates a role driver, calls `udc_start()`, and stores the role in `ci->roles[CI_ROLE_GADGET]`. `udc_start()` sets up the gadget object, creates DMA pools for queue heads and transfer descriptors, initializes endpoints, and calls `usb_add_gadget_udc()`.

When a gadget driver binds, `ci_udc_start()` enables EP0 OUT and IN, records `ci->driver`, and either starts the OTG FSM or connects when VBUS is active. Endpoint queueing enters through `ep_queue()`, then `_ep_queue()`, then `_hardware_enqueue()`, where requests are DMA-mapped, split into dTDs, linked to any existing queue, written into the dQH, and primed in hardware.

Interrupt handling is rooted at `udc_irq()`. Reset interrupts call `isr_reset_handler()`, which stops activity, resets hardware state, enables suspend interrupts, and allocates the EP0 status request. Port-change interrupts update speed and resume from suspend. Transfer interrupts call `isr_tr_complete_handler()`, which drains completed endpoint queues and handles setup packets on EP0.

EP0 setup handling first nukes old EP0 transfers, reads the setup packet under the setup guard, handles standard requests such as clear/set feature, get status, set address, test mode, and OTG HNP flags, and delegates unhandled requests to the bound gadget driver's `setup()` callback. Errors stall EP0.

Shutdown paths include endpoint disable/dequeue/nuke, gadget stop, VBUS disconnect, `ci_udc_stop()`, and `ci_hdrc_gadget_destroy()`, all of which clean request queues, DMA pools, and UDC registration.

## Dependencies
- Internal ChipIdea headers: `ci.h`, `udc.h`, `bits.h`, `otg.h`, `otg_fsm.h`, and `trace.h`.
- Linux USB gadget core APIs such as `usb_add_gadget_udc()`, `usb_gadget_giveback_request()`, `usb_ep_enable()`, `usb_gadget_map_request_by_dev()`, and `usb_udc_vbus_handler()`.
- DMA pools and DMA mapping for queue heads, transfer descriptors, linear buffers, and scatterlists.
- Runtime PM, pinctrl, USB PHY charger/event APIs, and optional OTG FSM support.
- ChipIdea register helpers such as `hw_read()`, `hw_write()`, `hw_test_and_clear()`, and `hw_device_reset()` supplied by the core driver.

## Integration Points
- Registers the gadget role into the ChipIdea role framework through `struct ci_role_driver`.
- Bridges the controller to composite/function drivers through the standard `usb_gadget` and `usb_ep` APIs.
- Cooperates with OTG FSM mode by deferring pullup behavior and starting/stopping FSM transitions for B-device and peripheral states.
- Calls platform `notify_event()` hooks for VBUS, pullup, and controller-stopped notifications.
- Uses tracepoints for prepared and completed transfer descriptors.
- Honors platform flags such as shared registers, aligned DMA requirements, and short-packet limits.

## Risks
- Endpoint queue manipulation is concurrency-sensitive because IRQ handlers, gadget callbacks, dequeue, suspend/resume, and completion giveback all share lists under `ci->lock`.
- Scatter-gather bounce handling rewrites `req->sg` and `req->num_sgs` temporarily; failure paths must restore mappings and buffers correctly.
- The hardware can still access the just-completed dTD, so cleanup is delayed through `pending_td`; mistakes here can cause use-after-free or controller lockup.
- EP0 has special direction switching and setup/status sequencing; incorrect handling can stall enumeration.
- The code contains revision-specific reprime logic for CI revisions 2.2 and 2.4, making regression risk hardware-dependent.
- Suspend, VBUS, pullup, OTG FSM, and runtime PM paths interact; missing state transitions can leave the gadget powered, disconnected, or unable to resume.

## Test/Build Signals
- Build coverage requires `CONFIG_USB_CHIPIDEA_UDC`, plus representative dual-role/OTG and PM configurations.
- Functional signals include successful gadget registration, enumeration at full and high speed, EP0 standard request handling, and successful bind/unbind of common gadget functions.
- I/O coverage should include bulk, interrupt, isochronous, zero-length packet, scatter-gather, request dequeue, endpoint halt/wedge, and reset during active transfers.
- PM and role-switch coverage should exercise VBUS connect/disconnect, runtime suspend/resume, system suspend/resume, OTG FSM peripheral states, and shared-register host/device switching.
