# Research: sources/linux/drivers/extcon/extcon-axp288.c

## Purpose
This driver detects USB charger type and VBUS state for the X-Powers AXP288 PMIC on Intel tablet platforms. It reports SDP/CDP/DCP and USB device states through extcon and can coordinate USB role switching.

## Important APIs and Data Structures
`struct axp288_extcon_info` stores the PMIC regmap, regmap IRQ data, IRQs, extcon devices, optional ID-pin extcon, notifier, USB role switch, work item, previous cable, and VBUS state. The driver recognizes `EXTCON_CHG_USB_SDP`, `EXTCON_CHG_USB_CDP`, `EXTCON_CHG_USB_DCP`, and `EXTCON_USB`.

## Control Flow
Probe obtains the parent `axp20x_dev`, locates an optional Cherry Trail USB role switch, optionally binds to the INT3496 ID extcon, snapshots VBUS, logs reset-source indicators, registers extcon, maps PMIC IRQs through regmap IRQ, registers threaded IRQ handlers, registers an ID notifier, sets the role switch before BC detection, enables charger detection, and enables wakeup.

On IRQ, `axp288_handle_chrg_det_event()` blocks P-unit I2C access, checks VBUS, reads BC detection status, maps detection results to extcon charger cables, clears previous state, sets new charger/USB state, and queues role-switch work when VBUS changes.

## Dependencies
The file depends on AXP20x MFD, regmap IRQ, ACPI/software nodes, x86 CPU matching, IOSF MBI serialization, USB role switch APIs, extcon provider APIs, and workqueues.

## Integration Points
It integrates with the AXP20x MFD child named `axp288_extcon`, `intel-xhci-usb-sw` software-node role switches, optional INT3496 extcon for ID state, and wakeup handling for charger insertion.

## Risks
Correct serialization with `iosf_mbi_block_punit_i2c_access()` is critical; every exit path must unblock. Role control depends on platform-specific software nodes and may defer probe. Unknown charger types fall back to SDP, which is safe but may underreport current capability.

## Test and Build Signals
Build requires `MFD_AXP20X`, x86 ACPI, IOSF MBI, USB support, and USB role switch. Runtime signals include successful PMIC IRQ mapping, extcon state transitions for charger insertion/removal, role switch changes, and wake from VBUS rising IRQ when enabled.
