# Research: sources/linux/drivers/extcon/extcon-palmas.c

## Purpose
This file provides USB extcon support for TI Palmas/TWL6035 devices. It reports USB device and USB host cable state from Palmas VBUS/ID comparators or optional GPIO-backed ID/VBUS inputs, and supports wakeup during suspend.

## Important APIs/Data Structures
- `palmas_extcon_cable[]` exposes `EXTCON_USB` and `EXTCON_USB_HOST`.
- The driver state is `struct palmas_usb`, defined by the Palmas MFD headers and populated here with parent `struct palmas`, extcon device, GPIOs, IRQ numbers, debounce state, wakeup flags, and a delayed work item for GPIO ID detection.
- `palmas_vbus_irq_handler()` reads `PALMAS_INT3_LINE_STATE` and updates `EXTCON_USB`.
- `palmas_id_irq_handler()` reads ID latch/source registers and updates `EXTCON_USB_HOST`.
- `palmas_gpio_id_detect()` implements the GPIO ID fallback with software debounce when hardware debounce is unavailable.

## Control Flow
Probe obtains parent Palmas state, reads DT or platform-data flags, optionally converts ID/VBUS detection to GPIO mode when GPIO descriptors are present, configures GPIO debounce, initializes delayed work, enables USB wakeup in the Palmas USB block, registers the extcon device, requests ID and VBUS IRQs from either regmap IRQs or GPIO IRQs, enables comparator interrupts, performs cold-plug detection, and marks the device wakeup-capable.

VBUS IRQs compare the new VBUS line state with `palmas_usb->linkstat` before issuing attach/detach extcon updates, reducing duplicate events. ID IRQs handle explicit ID_GND and ID_FLOAT latch conditions and also recover from inconsistent latch/source combinations using the current `linkstat`. GPIO ID IRQs only schedule delayed work, which reads the GPIO and reports host attached when ID is low.

Suspend enables wake on whichever IRQ sources are active. Resume disables wake and re-runs GPIO-backed VBUS/ID detection so state changes during suspend are reflected.

## Dependencies
- Palmas MFD APIs and register definitions: `palmas_read()`, `palmas_write()`, `palmas_update_bits()`, `palmas->irq_data`, and `struct palmas_usb`.
- Extcon provider APIs.
- GPIO descriptor APIs for optional ID and VBUS GPIOs.
- Device tree properties `ti,wakeup`, `ti,enable-id-detection`, `ti,enable-vbus-detection`, and optional `debounce-delay-ms`.
- PM sleep hooks and wake IRQ support.

## Integration Points
- Binds to platform driver `palmas-usb` with OF compatibles `ti,palmas-usb`, `ti,palmas-usb-vid`, `ti,twl6035-usb`, and `ti,twl6035-usb-vid`.
- Stores the USB state object in `palmas->usb` for parent/peer Palmas users.
- Publishes USB device and host extcon state to USB controller consumers.
- Uses Palmas regmap IRQ indices for native comparator mode and GPIO IRQs for external line mode.

## Risks
- The native ID handler has several fallback branches to handle inconsistent latch/source states; changes to Palmas interrupt semantics can affect attach/detach behavior.
- VBUS GPIO mode remuxes GPIO_1 through Palmas pad control, so board pinmux mistakes can break detection.
- `palmas_vbus_irq_handler()` does not check `palmas_read()` errors before using the line-state value.
- GPIO ID detection does not update `linkstat`, while native ID/VBUS detection does, so mixed modes may have subtly different internal state.
- Wake IRQ enabling returns only the last assignment in some branches, so partial wake-enable failures may not be fully represented.

## Test/Build Signals
- Build requires the Palmas MFD headers, extcon provider, GPIO consumer support, and PM sleep support for suspend/resume paths.
- Runtime signals include successful extcon registration, IRQ request success for selected native/GPIO detection mode, correct cold-plug reporting after `palmas_enable_irq()`, and wake-capable device state.
- Tests should cover native VBUS, native ID, GPIO ID with hardware and software debounce, GPIO VBUS remux, cold-plug host detection delay, wake from suspend on each enabled IRQ source, and no duplicate extcon events for spurious IRQs.
