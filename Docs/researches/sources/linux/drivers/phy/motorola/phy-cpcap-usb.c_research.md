# Research: sources/linux/drivers/phy/motorola/phy-cpcap-usb.c

## Purpose
This driver manages the USB PHY function inside Motorola CPCAP PMIC devices. It detects OTG cable state from CPCAP interrupt/status registers and VBUS voltage, switches pins between UART and USB modes, controls CPCAP USB register bits, and notifies the MUSB core about ID/VBUS state.

## Important APIs/Data Structures
`struct cpcap_phy_ddata` is the driver state: CPCAP `regmap`, `usb_phy`, delayed detection work, optional pinctrl states, optional mode GPIOs, IIO VBUS channel, `vusb` regulator, and state bits for active operation, VBUS sourcing, and dock detection. `struct cpcap_usb_ints_state` snapshots CPCAP interrupt state for ID, VBUS, session, and data-line signals. `enum cpcap_gpio_mode` encodes external line mux modes for USB, UART, disabled, and OTG.

Important functions include `cpcap_usb_detect()`, `cpcap_usb_set_uart_mode()`, `cpcap_usb_set_usb_mode()`, `cpcap_usb_init_interrupts()`, `cpcap_usb_init_iio()`, and the probe/remove pair. The driver also implements legacy OTG callbacks `set_host` and `set_peripheral`.

## Control Flow
Probe allocates state, obtains the parent CPCAP regmap and `vusb` regulator, creates a generic PHY provider, initializes optional pinctrl/GPIOs, validates the VBUS IIO voltage channel, registers named IRQs, registers the legacy USB PHY, marks the device active, and schedules immediate detection work.

Interrupts run through `cpcap_phy_irq_thread()`, which ignores events when inactive and otherwise schedules `cpcap_usb_detect()`. Detection reads CPCAP interrupt state, samples VBUS, then chooses host, dock, peripheral, or UART fallback behavior. Host mode sets USB mode, notifies `MUSB_ID_GROUND`, and enables VBUS output when needed. Peripheral mode disables VBUS sourcing, switches to USB mode, and notifies `MUSB_VBUS_VALID`. Idle mode clears VBUS provider/docked state, notifies `MUSB_VBUS_OFF`, and returns pins/registers to UART mode.

## Dependencies
The driver depends on platform device infrastructure, CPCAP MFD register definitions, regmap, regulators, IIO, GPIO descriptors, pinctrl, generic PHY, legacy USB PHY, and MUSB mailbox integration. Device-tree matching supports `motorola,cpcap-usb-phy` and `motorola,mapphone-cpcap-usb-phy`.

## Integration Points
The generic PHY provider uses `of_phy_simple_xlate`, while the legacy `usb_phy` object is registered with `usb_add_phy_dev()` for consumers that expect USB PHY/OTG state. The MUSB integration point is `musb_mailbox()`, which receives `MUSB_ID_GROUND`, `MUSB_VBUS_VALID`, and `MUSB_VBUS_OFF`. The hardware integration points are CPCAP `USBC1`, `USBC2`, `USBC3`, `INTS1`, `INTS2`, and `INTS4` registers, plus board-specific pinctrl states named `ulpi`, `utmi`, and `uart`.

## Risks
The detection state machine is timing-sensitive and depends on VBUS thresholds, ID state, and delayed rescheduling for dock enumeration. Optional GPIO/pinctrl paths intentionally disable lines before mode changes to avoid waking the modem; regressions there can cause spurious wakeups. MUSB mailbox failures are debug-only and do not abort state changes, so a mismatch between CPCAP hardware state and MUSB software state can be hard to diagnose.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_PHY_CPCAP_USB`, IIO, CPCAP MFD, regulator, USB PHY, and MUSB headers available. Runtime signals include successful probe, named IRQ registration, `vusb` regulator enable/disable, VBUS IIO reads, correct transitions for host cable, USB peripheral cable, dock, and no-cable UART fallback, plus clean remove that cancels delayed work and returns to UART mode.
