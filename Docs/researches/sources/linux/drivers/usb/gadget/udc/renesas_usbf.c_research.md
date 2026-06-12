# Research: sources/linux/drivers/usb/gadget/udc/renesas_usbf.c

## Purpose
Implements the Renesas USB Function controller UDC used by R-Car Gen3 and RZ/N1-style hardware. It provides a high-speed USB gadget with 16 fixed endpoint slots, EP0 control-transfer state handling, PIO and optional per-endpoint DMA data paths, VBUS handling through an AHB bridge interrupt, suspend/resume notification, and remote wakeup support.

## Important APIs/Data Structures
- `struct usbf_udc` is the controller state, containing the gadget, current gadget driver, register base, spinlock, remote-wakeup/suspend state, fixed endpoint array, EP0 state, canned setup reply, and EP0 buffer.
- `struct usbf_ep` wraps `usb_ep` with queue, direction, endpoint register windows, optional DMA register window, disabled/wedged/delayed-status flags, current interrupt status, and a bridge-DMA completion callback.
- `struct usbf_req` wraps `usb_request` with queue state, zero-packet tracking, DMA mapping state, transfer step, and DMA size.
- `enum usbf_ep0state` models EP0 setup, data, and status phases.
- `usbf_ep_info[]` defines the fixed endpoint names, capabilities, internal RAM base addresses, single/double buffering, and max packet limits.
- `usbf_ep_ops` supplies endpoint enable/disable, queue/dequeue, halt/wedge, and request allocation/free to gadget functions.
- `usbf_gadget_ops` supplies frame query, pullup, UDC start/stop, self-powered flag, and remote wakeup.

## Control Flow
Probe maps registers, enables runtime PM, releases the EPC reset bit, initializes the gadget object and endpoint table from `USBF_REG_USBSSCONF`, validates endpoint type/buffer hardware state with `usbf_epn_check()`, requests the EPC and AHB/EPC IRQs, configures AHB burst and USB control options, and registers the gadget UDC.

`usbf_udc_start()` stores the gadget driver and enables VBUS interrupt handling. `usbf_pullup()` attaches by enabling the PHY signal and bus-reset/speed/suspend/resume interrupts, or detaches by disabling interrupts, nuking active endpoints, and removing the pullup. The EPC IRQ handles resume, reset, speed changes, EP0 and endpoint interrupts, and suspend. The AHB/EPC IRQ handles VBUS level changes through `usb_udc_vbus_handler()` and bridge-level DMA completion callbacks.

EP0 setup reads two setup data registers, sets the EP0 state machine according to transfer direction and length, handles standard GET_STATUS, CLEAR_FEATURE, SET_FEATURE, SET_ADDRESS, and SET_CONFIGURATION requests locally where appropriate, and delegates other requests to the gadget driver's `setup()` callback. Endpoint queues drive either PIO helpers or DMA state machines; completion paths call `usb_gadget_giveback_request()` outside the spinlock and then restart queued transfers.

## Dependencies
Depends on platform resources with two IRQs, runtime PM, USB gadget core, DMA mapping helpers, register polling helpers, and USB chapter 9 definitions. The driver uses fixed hardware register layout and endpoint availability from `USBF_REG_USBSSCONF`, and assumes clock/reset preparation outside this file except for clearing the EPC reset bit.

## Integration Points
Registers as platform driver `usbf_renesas` for compatible `renesas,rzn1-usbf` and as a gadget UDC named after the platform driver's name. It integrates VBUS changes with `usb_udc_vbus_handler()`, gadget reset with `usb_gadget_udc_reset()`, state changes with `usb_gadget_set_state()`, and request completion with `usb_gadget_giveback_request()`. Gadget functions see fixed endpoint names such as `ep1-bulk`, `ep6-int`, and `ep10-iso` with capabilities derived from `usbf_ep_info[]`.

## Risks
Endpoint capabilities are fixed by hardware; mismatches detected at probe are fatal. DMA requires 32-bit aligned request buffers and falls back to PIO otherwise, so performance and behavior can vary by buffer alignment. DMA OUT completion has bridge-level ordering constraints and polling timeouts for short/null packet cases. EP0 has a complex phase machine with delayed status support, so dequeue, stall, or delegated setup failure can leave control transactions inconsistent unless the reset/stall paths run. Remote wakeup is only valid after the feature is enabled by the host. Detach and reset paths nuke endpoint queues, which gadget functions must tolerate.

## Test/Build Signals
Build with the Renesas USBF UDC, USB gadget core, runtime PM, and OF platform support. Runtime signals include a `USBF version` probe log, successful `usbf_renesas` UDC registration, VBUS-driven transition to powered/not-attached states, full/high-speed enumeration, correct EP0 standard request handling, endpoint capability validation logs without errors, working PIO for unaligned buffers, working DMA for aligned bulk/interrupt/isochronous transfers, suspend/resume callbacks, and remote wakeup behavior when enabled.
