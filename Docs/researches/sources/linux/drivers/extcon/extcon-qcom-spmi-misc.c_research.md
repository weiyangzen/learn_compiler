# Research: sources/linux/drivers/extcon/extcon-qcom-spmi-misc.c

## Purpose
This file implements a small Qualcomm PM8941 SPMI MISC USB extcon provider. It reports USB host state from the USB ID interrupt line and USB device state from the VBUS interrupt line, using IRQ chip line-level queries instead of direct GPIO descriptors.

## Important APIs/Data Structures
- `struct qcom_usb_extcon_info` stores the extcon device, optional ID/VBUS IRQs, delayed detection work, and debounce period.
- `qcom_usb_extcon_cable[]` exposes `EXTCON_USB` and `EXTCON_USB_HOST`.
- `qcom_usb_extcon_detect_cable()` reads IRQ line levels with `irq_get_irqchip_state()` and updates extcon state and SuperSpeed properties.
- `qcom_usb_irq_handler()` debounces both ID and VBUS IRQs by scheduling delayed work.

## Control Flow
Probe allocates state, registers an extcon device, advertises `EXTCON_PROP_USB_SS` for USB and USB host, initializes a 5 ms debounce, sets up autocancel delayed work, obtains optional named IRQs `usb_id` and `usb_vbus`, requests handlers for any present IRQs, rejects devices with neither IRQ, enables device wakeup, and performs initial detection synchronously.

Detection checks ID first. If the ID line level is low, USB host is active and the SuperSpeed property is set true before syncing host state. Detection then checks VBUS; if the line is high, USB device is active and its SuperSpeed property is set true before syncing device state.

Suspend enables IRQ wake for present IRQs if the device may wake the system; resume disables them. The code does not explicitly re-run detection on resume.

## Dependencies
- Platform IRQ resources named `usb_id` and/or `usb_vbus`.
- IRQ chip support for `IRQCHIP_STATE_LINE_LEVEL`.
- Extcon provider APIs and property support.
- Devm helpers for delayed work autocancel and wakeup initialization.

## Integration Points
- Binds as platform driver `extcon-pm8941-misc` with OF compatible `qcom,pm8941-misc`.
- Adapts PMIC MISC ID/VBUS lines to generic extcon USB and USB-host consumers.
- Based conceptually on GPIO USB extcon but integrated through PMIC IRQ resources rather than GPIO descriptors.

## Risks
- If `irq_get_irqchip_state()` is unsupported by the underlying irqchip, detection returns early and no extcon update occurs.
- SuperSpeed properties are only set true on active states; the code does not explicitly clear them when lines become inactive.
- Resume only disables wake IRQs and does not force a state refresh, so state changes while suspended may rely on wake IRQ delivery.
- If both ID and VBUS are active, both extcon states can be set independently; consumers expecting mutual exclusion may need to handle this.

## Test/Build Signals
- Build requires extcon provider, platform IRQ support, and irqchip line-state support.
- Runtime signals include at least one valid named IRQ, successful extcon registration, property capability setup, and correct initial state from line-level reads.
- Tests should cover ID-only, VBUS-only, both IRQs present, missing IRQ rejection, debounce behavior, wake IRQ enable/disable, and irqchip-state read failures.
