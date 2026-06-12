# Research: sources/linux/drivers/usb/atm/speedtch.c

## Purpose
This file implements the Alcatel SpeedTouch USB xDSL modem mini-driver for `usbatm`. It claims the device's interfaces, optionally uploads two-stage firmware, configures bulk or isochronous data transfer, monitors DSL line status, and exposes the modem as an ATM device through the shared core.

## Important APIs and Data Structures
`struct speedtch_instance_data` holds the `usbatm` instance, a snapshot of module parameters, status and resubmit timers, status work, an interrupt URB, interrupt data, and a scratch buffer. `struct speedtch_params` captures altsetting, DSL rate/mode, and modem option bytes. Important callbacks include `speedtch_bind()`, `speedtch_heavy_init()`, `speedtch_atm_start()`, and `speedtch_atm_stop()`.

## Control Flow
USB probe calls `usbatm_usb_probe()`. Bind verifies vendor-specific class, claims all interfaces, picks the data interface altsetting, optionally enables isochronous mode, sets up status work/timers and interrupt URB, detects whether firmware is already running, and resets if firmware is needed. Heavy init finds stage 1 and stage 2 firmware names with revision fallbacks, uploads both blocks, sets the data interface, optionally enables software buffering, and sends a control-message initialization sequence. ATM start derives the MAC from the serial string, starts synchronization, submits the interrupt URB, and starts status polling. Stop tears down timers, URB resubmission, and work.

## Dependencies
The file depends on USB control/bulk/interrupt transfers, firmware loader, `usbatm`, ATM signaling, workqueues, timers, and module parameters controlling firmware and link behavior.

## Integration Points
The `speedtch_usbatm_driver` supplies endpoints and optional isochronous input to `usbatm`. The USB driver matches VID/PID `06b9:4061`, uses `usbatm_usb_disconnect()`, and handles reset hooks.

## Risks
Firmware naming and revision fallback are runtime-sensitive. Interface claiming spans multiple interfaces and must be reversed correctly. Status handling mixes interrupt notification, timer polling, and resubmission timers, making shutdown ordering important. MAC parsing assumes a 12-hex-character serial string.

## Test and Build Signals
Build coverage requires `USB_SPEEDTOUCH`, `USB_ATM`, and firmware loader. Runtime signals include stage firmware detection/upload, correct bulk/isoc altsetting selection, ATM device registration, link-rate updates on status `0x20`, polling fallback when interrupt URB submission fails, and clean disconnect without pending work.
