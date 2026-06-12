# Research: sources/linux/drivers/usb/renesas_usbhs/mod_gadget.c

## Purpose

This file implements the USB gadget/UDC mode for Renesas USBHS. It exposes a `usb_gadget`, manages gadget endpoints backed by USBHS pipes, handles control requests on endpoint zero, queues gadget requests through the FIFO packet engine, and coordinates pullup/VBUS state with the common hotplug layer.

## Important APIs/Data Structures

`struct usbhsg_gpriv` owns the `usb_gadget`, `usbhs_mod`, endpoint array, bound gadget driver, optional transceiver, VBUS state, and status flags. `struct usbhsg_uep` represents one USB endpoint and its assigned pipe. `struct usbhsg_request` wraps a `usb_request` and `usbhs_pkt`.

The file provides `usb_ep_ops` via `usbhsg_ep_ops`, `usb_gadget_ops` via `usbhsg_gadget_ops`, and module entry points through `usbhs_mod_gadget_probe()` and `usbhs_mod_gadget_remove()`.

## Control Flow

Gadget probe allocates endpoint state sized to the pipe table, optionally gets a legacy USB transceiver, registers its mode object, initializes the gadget and endpoint capability lists, and registers the UDC with `usb_add_gadget_udc()`. Hardware access is deferred until mode start.

Start is gated by both USBHS hotplug start and gadget-driver registration. Once both are present, it initializes FIFO and pipes, allocates/configures DCP, enables function mode and pullup as appropriate, and installs device-state/control-stage IRQ callbacks. Stop clears FIFO callbacks, disables IRQ callbacks, resets speed/test mode/function mode, disables every endpoint, and notifies the function driver on disconnect.

Endpoint enable allocates a matching pipe, sets endpoint number/maxpacket, and chooses DMA push or DMA pop handlers. Request queueing wraps `usb_request` into `usbhs_pkt` and starts FIFO processing. Endpoint halt/wedge manipulates pipe STALL state and observes the USB gadget rule that IN endpoints with queued/transmittable data return `-EAGAIN`.

Control-stage IRQ handling decodes the controller stage, sets DCP handlers, reads setup requests, handles standard clear/set feature and get status locally when possible, otherwise delegates to the gadget driver setup callback.

## Dependencies

The file depends on Linux USB gadget APIs, DMA mapping helpers, legacy USB PHY/OTG APIs, USB chapter 9 definitions, the common USBHS core, pipe and FIFO helpers, and the `mod.c` interrupt dispatch layer.

## Integration Points

`common.c` starts/stops this module after cable/VBUS detection. `fifo.c` executes queued `usbhs_pkt` transfers and calls back into `usbhsg_queue_done()`. `pipe.c` allocates, configures, stalls, clears, and frees endpoint pipes. A legacy transceiver can provide VBUS session state through `vbus_session()` and `otg_set_peripheral()`.

## Risks

The code uses both endpoint-local locks and the global USBHS lock; giveback paths deliberately drop and reacquire the global lock. Endpoint disable references `uep->pipe` after freeing the pipe, so ordering relies on the saved pointer and current code path. Control request handling must not access unconfigured endpoint pipes. DMA mapping forbids scatter/gather. Start/stop gating by status bits means driver binding and cable state can arrive in either order and must stay idempotent.

## Test/Build Signals

Build coverage requires `CONFIG_USB_RENESAS_USBHS_UDC`, USB gadget core, and DMA mapping APIs. Runtime signals include "gadget probed", UDC registration, function-driver bind/start, DCP setup handling, endpoint enable/disable, successful request completion/giveback, pullup toggling, VBUS session hotplug scheduling, and correct disconnect callbacks. Tests should include enumeration, standard control requests, bulk/interrupt IN and OUT, stall/clear halt, zero-length packets, suspend, disconnect, and DMA fallback.
