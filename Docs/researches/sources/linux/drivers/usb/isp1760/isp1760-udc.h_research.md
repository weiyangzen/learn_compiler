# Research: sources/linux/drivers/usb/isp1760/isp1760-udc.h

## Purpose
Declares the ISP1760/ISP1761 device-controller state, endpoint model, EP0 control-state enum, and UDC registration contract used by the gadget implementation and common core.

## Important APIs/Data Structures
`enum isp1760_ctrl_state` models EP0 as setup, data IN, data OUT, or status. `struct isp1760_ep` wraps `struct usb_ep` with queue, address, maxpacket, name, descriptor, RX-pending, halted, and wedged state. `struct isp1760_udc` stores the parent ISP device, IRQ, regmap fields, gadget driver, `struct usb_gadget`, lock, VBUS timer, endpoint array, EP0 request metadata, connection state, chip variant, and device status bits.

## Control Flow
The header has no executable flow. When `CONFIG_USB_ISP1761_UDC` is enabled it declares real register/unregister functions; otherwise inline stubs let common core builds omit the gadget object.

## Dependencies
Depends on I/O resources, lists, spinlocks, timers, USB gadget types, and device-controller field enums from `isp1760-regs.h`.

## Integration Points
Included by `isp1760-core.h`, `isp1760-core.c`, and `isp1760-udc.c`. The shared `struct isp1760_device` embeds this UDC state, and core registration populates regmap fields before UDC registration.

## Risks
The endpoint array has 15 entries representing EP0 plus IN/OUT pairs for endpoints 1-7; IRQ and endpoint lookup logic must preserve this mapping. EP0 metadata is protected by `udc->lock`; gadget callbacks can run outside that lock after completion. Stubbed registration returns success when UDC is disabled, so callers must gate role selection with Kconfig and chip capability.

## Test/Build Signals
Build signals are successful dual-role, host-only, and gadget-only configurations. Runtime signals include correct endpoint names/caps, EP0 state transitions, and safe no-op behavior when gadget support is not built.
