# Research: sources/linux/drivers/extcon/extcon-usb-gpio.c

## Purpose
This file implements a generic USB extcon provider backed by ID and/or VBUS GPIOs. It converts GPIO levels into mutually exclusive USB device and USB host extcon states and supports debounce, wakeup, and suspend pinctrl transitions.

## Important APIs/Data Structures
- `struct usb_extcon_info` stores device, extcon, optional ID/VBUS GPIO descriptors, IRQs, debounce jiffies, and delayed detection work.
- `usb_extcon_cable[]` exposes `EXTCON_USB` and `EXTCON_USB_HOST`.
- `usb_extcon_detect_cable()` reads GPIOs and updates extcon state.
- `usb_irq_handler()` schedules delayed detection on ID or VBUS edge interrupts.

## Control Flow
Probe requires an OF node, obtains optional `id` and `vbus` GPIOs, rejects devices with neither, registers the extcon device, tries hardware debounce on available GPIOs, falls back to software debounce if needed, initializes delayed work, maps GPIOs to IRQs, requests threaded edge-triggered IRQ handlers, stores drvdata, marks the device wakeup-capable, and performs initial detection.

Detection treats missing ID as high and missing VBUS as equal to ID. It clears inactive states first, then reports USB host if ID is low; otherwise it reports USB device if VBUS is high. This preserves the rule that USB and USB-host are not active at the same time when both signals are present.

Remove cancels delayed work and disables wakeup. Suspend enables wake IRQs when the device may wake the system, otherwise selects sleep pinctrl state. Resume restores default pinctrl when needed, disables wake IRQs, and queues immediate detection.

## Dependencies
- GPIO descriptor API, GPIO-to-IRQ mapping, and optional GPIO hardware debounce.
- Extcon provider API.
- Platform device/OF matching.
- Pinctrl sleep/default states for non-wakeup suspend.
- PM sleep and IRQ wake APIs.

## Integration Points
- Binds to OF compatible `linux,extcon-usb-gpio` and platform ID `extcon-usb-gpio`.
- Publishes USB device and host state to USB controller consumers on boards with simple ID/VBUS GPIO wiring.
- Serves as a reference pattern for similar drivers such as Qualcomm SPMI MISC extcon.

## Risks
- If only ID is present, VBUS is synthesized from ID, so the driver reports host for ID low and device for ID high rather than distinguishing disconnected from device.
- If only VBUS is present, ID is synthesized high, so host mode can never be reported.
- Hardware debounce is attempted sequentially; fallback to software debounce is global if either debounce operation fails.
- Wake IRQ enable failure for VBUS after ID wake was enabled triggers rollback, but resume rollback on disable failure can re-enable ID wake and return an error.

## Test/Build Signals
- Build requires extcon provider, GPIO consumer, IRQ, platform, pinctrl, and PM sleep support.
- Runtime signals include successful GPIO acquisition, extcon registration, IRQ request for each present GPIO, and correct initial detection.
- Tests should cover ID+VBUS truth table, ID-only behavior, VBUS-only behavior, hardware debounce success/failure, suspend/resume with and without wakeup, pinctrl transitions, and IRQ-triggered delayed detection.
