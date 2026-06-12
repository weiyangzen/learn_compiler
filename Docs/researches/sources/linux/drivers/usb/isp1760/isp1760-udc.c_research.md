# Research: sources/linux/drivers/usb/isp1760/isp1760-udc.c

## Purpose
Implements the ISP1761/ISP1763 USB device controller as a Linux USB gadget UDC. It manages gadget registration, endpoint enable/disable, request queueing, EP0 control transfers, FIFO access, VBUS polling, bus reset/suspend/resume, and shared IRQ handling.

## Important APIs/Data Structures
`struct isp1760_request` wraps `struct usb_request` with queue linkage, endpoint pointer, and current packet size. `struct isp1760_udc` and `struct isp1760_ep` are declared in `isp1760-udc.h`. Endpoint ops are collected in `isp1760_ep_ops`; gadget ops in `isp1760_udc_ops`. Public role APIs are `isp1760_udc_register()` and `isp1760_udc_unregister()`.

## Control Flow
Registration initializes locks/timer, validates the controller by scratch and chip-ID reads, resets DC mode, requests the shared IRQ, initializes static gadget fields and endpoint objects, and calls `usb_add_gadget_udc()`. Gadget start stores the gadget driver, marks the device attached, enables global DC interrupts, initializes hardware, and enables pullup. EP0 setup IRQ reads the setup packet, advances to data/status state, handles standard requests where possible, or delegates to the gadget driver. Endpoint queueing either transmits IN data immediately, arms EP0 OUT data reception, or waits for RX pending data. IRQ handling clears masked DC interrupt status, processes VBUS, bus reset, endpoint TX/RX, EP0 setup, resume, suspend/disconnect, and high-speed status events.

## Dependencies
Depends on USB gadget core, regmap accessors configured by core, timers, shared IRQs, list queues, spinlocks, USB control request helpers, and local register definitions. It uses `isp1760_set_pullup()` from common core for connection control.

## Integration Points
Registered by `isp1760_register()` when UDC support and a UDC-capable chip are enabled. Gadget drivers bind through the standard UDC core and use the exposed endpoint list. The UDC shares chip registers and often the IRQ line with the HCD side in dual-role builds.

## Risks
EP0 state handling is explicit and sensitive to setup/data/status ordering. FIFO reads/writes intentionally avoid reading or writing more than one extra byte; mistakes can consume data from the next packet or leave stale bytes. Several TODOs note unsupported remote wakeup/test mode, incomplete `short_not_ok`, endpoint disable IRQ synchronization, and reset-all-endpoints behavior. Shared IRQ status must be masked and cleared correctly to avoid storms or lost endpoint events.

## Test/Build Signals
Build signals include gadget API compatibility and optional stubs when UDC is disabled. Runtime signals include UDC scratch/chip-ID validation, gadget registration success, standard request handling, endpoint queue completion callbacks, VBUS poll disconnect behavior, and high-speed/full-speed state transitions after reset.
