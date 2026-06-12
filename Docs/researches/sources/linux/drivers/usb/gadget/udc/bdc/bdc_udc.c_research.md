# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_udc.c

## Purpose
This file implements the BDC gadget-facing UDC layer and main interrupt dispatch. It handles connection/disconnection events, link-state changes, remote wake behavior, gadget ops, UDC registration, EP0 initial configuration, and status report ring processing.

## Important APIs and Data Structures
Externally visible functions are `bdc_sr_uspc()`, `bdc_udc_init()`, and `bdc_udc_exit()`. The file defines `struct usb_gadget_ops bdc_gadget_ops` with wakeup, self-powered, pullup, start, and stop operations. It also defines `bdc_gadget_ep0_desc`, connection-speed strings, and the delayed work handler for function-wake notifications.

## Control Flow
`bdc_udc_init()` sets gadget fields, requests the IRQ, initializes endpoints, registers the UDC, preallocates EP0 BD list, initializes delayed work, and enables global interrupts. `bdc_udc_interrupt()` checks global and SRR interrupt pending bits, walks status reports from the software DQP to hardware EQP, dispatches XSF and USPC reports through handler arrays, advances the SRR dequeue pointer, acknowledges hardware, and performs deferred reinit if requested.

USPC handling detects VBUS, connection, disconnection, reset, and link-state changes. On connect it determines speed, sets EP0 maxpacket, configures EP0, and moves gadget state to default. On disconnect it disables EP0, calls gadget disconnect, clears status bits, and requests reinit. Link-state handling invokes gadget suspend/resume and manages remote-wakeup/function-wake notification timing.

## Dependencies
This file depends on `bdc.h`, `bdc_ep.h`, `bdc_cmd.h`, `bdc_dbg.h`, Linux gadget APIs, interrupt APIs, delayed work, spinlocks, and USB chapter 9 definitions. It relies on endpoint and command code for EP0 enable/configuration and function-wake commands.

## Integration Points
The USB gadget core calls `bdc_gadget_ops`. `bdc_core.c` calls `bdc_udc_init()` and `bdc_udc_exit()` from platform probe/remove. Status report function pointers initialized in core route SRR events into `bdc_sr_uspc()` and `bdc_sr_xsf()`.

## Risks
Interrupt handling runs under `bdc->lock` but calls into gadget driver callbacks with lock dropped in some paths, so state must remain coherent across callbacks. Disconnection triggers reinit after SRR processing, making timing sensitive. Remote wake uses delayed retry of Function Wake notifications and depends on transfers clearing `FUNC_WAKE_ISSUED`. `bdc_udc_set_selfpowered()` appears to set the self-powered status bit when `is_self` is false and clear it when true, which is counterintuitive and worth reviewing against hardware expectations.

## Test and Build Signals
Runtime signals include connect speed logs, gadget state changes, successful EP0 configuration, IRQ handling without "Global irq pending but SRR IP is 0" warnings, suspend/resume callbacks, and remote wake behavior. Build validates gadget ops and UDC registration symbols.
