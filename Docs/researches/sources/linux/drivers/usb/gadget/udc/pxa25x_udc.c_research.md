# Research: sources/linux/drivers/usb/gadget/udc/pxa25x_udc.c

## Purpose

`pxa25x_udc.c` implements a platform USB gadget UDC driver for Intel PXA25x/PXA26x and similar IXP4xx full-speed USB device controllers. It presents the fixed hardware endpoints as Linux gadget endpoints, manages D+ pullup and VBUS policy, handles control endpoint protocol quirks, and transfers data using PIO rather than DMA.

The file contains the PXA25x register map, endpoint register helpers, endpoint and gadget operation implementations, interrupt handling, a statically allocated controller instance, platform probe/remove/shutdown, and optional suspend/resume behavior.

## Important APIs/Data Structures

- `struct pxa25x_udc memory` is the statically allocated controller instance. It embeds the `usb_gadget`, EP0, and up to 15 non-control endpoints depending on `CONFIG_USB_PXA25X_SMALL`.
- `struct pxa25x_udc`, `struct pxa25x_ep`, `struct pxa25x_request`, `enum ep0_state`, and debug/stat structures are declared in `pxa25x_udc.h` and used throughout this file.
- `pxa25x_ep_ops` supplies endpoint operations: enable, disable, request alloc/free, queue, dequeue, set halt, FIFO status, and FIFO flush.
- `pxa25x_udc_ops` supplies gadget operations: get frame, remote wakeup, VBUS session, pullup, VBUS draw, UDC start, and UDC stop.
- Register access helpers `udc_set_reg()`, `udc_get_reg()`, endpoint register wrappers, and `udc_set_mask_UDCCR()`/`udc_clear_mask_UDCCR()` guard against unsafe read-modify-write on registers with interrupt-acknowledge bits.
- EP0 control state is tracked with `EP0_IDLE`, `EP0_IN_DATA_PHASE`, `EP0_OUT_DATA_PHASE`, `EP0_END_XFER`, and `EP0_STALL`.

## Control Flow

Probe starts in `pxa25x_udc_probe()`. It verifies the CPU ID using CP15 revision bits, sets `has_cfr` for chips with `UDCCFR`, obtains platform IRQ, maps registers, gets the clock, reads platform data, optionally requests a D+ pullup GPIO, initializes the EP0 stall watchdog timer, stores global/controller pointers, disables and reinitializes hardware/software state, requests the UDC IRQ, creates debugfs output, and registers the gadget with `usb_add_gadget_udc()`.

Binding a gadget driver calls `pxa25x_udc_start()`, which stores the driver, marks pullup desired, and optionally binds to a transceiver OTG peripheral. Actual hardware enablement is governed by `pullup()`, which requires VBUS, pullup request, and non-suspended state. Enabling turns on the clock and calls `udc_enable()`; disabling calls `stop_activity()`, `udc_disable()`, and turns off the clock.

Endpoint enabling validates that the descriptor matches the statically assigned endpoint address/type/maxpacket. The hardware endpoint layout is fixed, so `pxa25x_ep_enable()` mostly records the descriptor, resets software stopped state, sets maxpacket, and flushes the FIFO. Disable drains queued requests with `nuke()`, flushes the FIFO, clears the descriptor, and marks the endpoint stopped.

Request queueing in `pxa25x_ep_queue()` validates request/endpoint/device state, initializes status and actual length, and, if the queue is empty and the endpoint is running, tries to perform immediate PIO. For EP0 it dispatches according to the EP0 state; for IN endpoints it writes packets when transmit FIFO service is available; for OUT endpoints it reads packets when receive FIFO service is available. Remaining work is left on the queue and endpoint PIO interrupts are enabled.

PIO helpers `write_packet()`, `write_fifo()`, `write_ep0_fifo()`, `read_fifo()`, and `read_ep0_fifo()` move bytes between request buffers and endpoint data registers. Completion uses `done()`, which removes the request, sets status, temporarily stops the endpoint, and calls `usb_gadget_giveback_request()`.

`handle_ep0()` implements control request handling. It reads SETUP packets, tracks standard SET_CONFIGURATION/SET_INTERFACE/SET_ADDRESS automagic, calls the gadget driver's `setup()` callback, starts data/status phases, stalls on unsupported requests, and uses a watchdog to reassert EP0 stall when hardware loses it. `handle_ep()` services non-control endpoint interrupts by clearing status bits and advancing queued IN/OUT PIO.

`pxa25x_udc_irq()` loops while it handles work. It acknowledges suspend, resume, and reset bits in `UDCCR`; reset start calls `reset_gadget()`, reset end sets full-speed state. If endpoint interrupt status is pending, it services EP0 and each unmasked non-control endpoint, then acknowledges the relevant `USIR` bits.

Removal unregisters the gadget, disables pullup policy, removes debugfs, clears transceiver/global state, and refuses to proceed if a gadget driver is still bound. PM suspend forces logical disconnect and disables the active controller through `pullup()`; resume restores active policy.

## Dependencies

This file depends on Linux platform device, GPIO, clock, IRQ, timer, debugfs/seq_file, DMA headers though DMA is intentionally unused for transfers, USB gadget/ch9/OTG APIs, PXA2xx platform data, and ARM/IXP register conventions. It includes `pxa25x_udc.h` for the driver data structures and extra PXA25x-specific definitions.

The driver requires board/platform data for pullup GPIO or `udc_command` where software D+ pullup control is available. It can optionally work with a USB PHY/transceiver for VBUS draw reporting and OTG peripheral association.

## Integration Points

- USB gadget framework: exports `usb_ep_ops` and `usb_gadget_ops`, calls gadget driver `setup`, `disconnect`, `suspend`, `resume`, and reset callbacks, and registers with `usb_add_gadget_udc()`.
- Platform bus: binds as `"pxa25x-udc"` through `module_platform_driver()`.
- Board support: consumes `struct pxa2xx_udc_mach_info`, D+ GPIO, and optional board `udc_command()`.
- Debugfs: optional controller/endpoint/register state dump when gadget debugfs is enabled.
- Power and clock: uses a UDC clock that is enabled only while the pullup/VBUS/suspend policy says the device should be active.

## Risks

- The file contains an apparent argument-order hazard in calls to `udc_set_reg()` inside `udc_set_mask_UDCCR()`, `udc_clear_mask_UDCCR()`, and `udc_ack_int_UDCCR()` as shown in this source: the helper signature is `(dev, reg, val)`, while those calls pass the value before `UDCCR`. That would be a serious register write bug if not corrected elsewhere.
- EP0 behavior depends on hardware "automagic" and chip errata. SET_CONFIGURATION, SET_INTERFACE, and SET_ADDRESS handling is fragile and varies with `has_cfr`.
- Clearing or setting `UDCCR` bits can acknowledge interrupts; helper misuse can lose reset/suspend/resume events.
- DMA is deliberately avoided because OUT-DMA is documented as buggy; adding DMA would require careful toggle, alignment, and chip-revision handling.
- Endpoint configurations are fixed. SET_INTERFACE is effectively unsupported beyond restricted cases, and halt clear cannot be implemented in software.
- Locking is largely local IRQ disable rather than fine-grained spinlocks, so callback reentry and interrupt latency changes need careful review.

## Test/Build Signals

- Build coverage should include the PXA25x/IXP4xx UDC Kconfig path, both normal and `CONFIG_USB_PXA25X_SMALL` endpoint layouts if maintained.
- Compile checks should catch helper prototype mismatches only if argument types differ; because register offsets and values are both integer-like, review/static analysis is important.
- Runtime smoke signals are successful platform probe, pullup activation, USB full-speed reset/enumeration, correct EP0 descriptor/configuration handling, bulk/interrupt/iso endpoint PIO transfer completion, clean disconnect/reset queue draining, and suspend/resume forcing host-visible disconnect.
