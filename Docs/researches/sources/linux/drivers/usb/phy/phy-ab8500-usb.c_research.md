# Research: sources/linux/drivers/usb/phy/phy-ab8500-usb.c

## Purpose
This file implements the AB8500/AB8505 USB transceiver driver. It decodes ABx500 link-status interrupts, manages USB PHY power rails and clocking, applies PHY tuning/workarounds, and notifies UX500 MUSB about host, peripheral, charger, and ACA cable states.

## Important APIs/Data Structures
Important enums describe AB8500 and AB8505 link statuses plus local modes `USB_IDLE`, `USB_PERIPHERAL`, `USB_HOST`, `USB_DEDICATED_CHG`, and `USB_UART`. `struct ab8500_usb` stores `usb_phy`, MFD device, regulator handles, sysclk, pinctrl state, current mode, notifier data, previous link state, and feature flags. Key functions include `abx500_usb_link_status_update()`, `ab8500_usb_disconnect_irq()`, `ab8500_usb_set_host()`, and `ab8500_usb_set_peripheral()`.

## Control Flow
Probe rejects unsupported early silicon, allocates PHY/OTG state, sets flags by chip family, gets regulators and sysclk, registers IRQs, adds the PHY, applies tuning values, runs watchdog/restart workarounds, and processes initial link status. Link-status IRQs read ABx500 registers and dispatch to AB8500 or AB8505 decoding. Decoding transitions local mode, enables host/peripheral PHY power when entering active modes, and calls the `usb_phy` notifier with `UX500_MUSB_*` events. Disconnect IRQs disable the active PHY path and emit cleanup notifications.

## Dependencies
The driver depends on ABx500 MFD register APIs, AB8500 revision helpers, regulator framework, pinctrl, clocks, USB OTG/PHY APIs, interrupts, and `linux/usb/musb-ux500.h` event definitions.

## Integration Points
It registers a USB2 PHY consumed by `ux500.c`. Its notifier events drive UX500 MUSB role/VBUS behavior. Platform IRQ names include `USB_LINK_STATUS`, `ID_WAKEUP_F`, and `VBUS_DET_F`.

## Risks
State handling is highly silicon-revision-specific and includes watchdog and tuning workarounds. Some register updates happen in IRQ-thread context, while `set_host`/`set_peripheral` defer disabling through work because callers may be atomic. Regulator voltage restore must not disrupt other Vintcore consumers.

## Test/Build Signals
Build is controlled by `CONFIG_AB8500_USB` and `AB8500_CORE`. Runtime signals include IRQ registration, PHY registration, revision init log, link status transitions, MUSB notifier activity, charger event reporting, and regulator/clock enable-disable correctness.
