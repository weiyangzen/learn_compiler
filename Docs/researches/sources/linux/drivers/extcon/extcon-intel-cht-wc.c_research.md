# Research: sources/linux/drivers/extcon/extcon-intel-cht-wc.c

## Purpose
This driver handles charger detection, USB ID role detection, mux control, and optional power-supply reporting for Intel Cherry Trail Whiskey Cove PMIC platforms. It reports USB, host, and charger extcon states and can set a USB role switch.

## Important APIs and Data Structures
`struct cht_wc_extcon_data` stores the PMIC regmap, extcon device, optional USB role switch, optional VBUS boost regulator, optional power supply, current USB type, previous cable, host state, and regulator state. It uses `enum extcon_intel_usb_id` from `extcon-intel.h`.

## Control Flow
Probe gets the PMIC regmap and IRQ, allocates extcon, applies board-model special handling, optionally finds a role switch and VBUS regulator, optionally registers a USB power_supply, enables software control, disables external charging, registers extcon, reads initial power-source status, sets the PHY mux, handles initial power-source state, requests the IRQ, and unmasks relevant PMIC IRQs.

`cht_wc_extcon_pwrsrc_event()` reads ID/VBUS state, detects host vs device/charger, controls charging disable, OTG mode, VBUS boost, USB data mux routing, charger type, extcon states, USB role switch, and power-supply notifications.

## Dependencies
The file depends on Intel SoC PMIC MFD data, regmap, extcon, USB role switch, regulator, power_supply, software nodes, and the local Intel USB-ID enum.

## Integration Points
It binds as `cht_wcove_pwrsrc`, consumes board model IDs from the Whiskey Cove PMIC core, integrates with `intel-xhci-usb-sw` role-switch software nodes, and may expose a parent USB power_supply named `cht_wcove_pwrsrc`.

## Risks
Board-specific paths are tightly coupled to known Cherry Trail devices. Role-switch and regulator lookup can defer probe. The driver directly manipulates PMIC GPIO/control registers instead of using a GPIO provider, so register semantics must stay accurate. Charger detection falls back to SDP on timeout or failure.

## Test and Build Signals
Build requires `INTEL_SOC_PMIC_CHTWC`, USB support, power_supply, and role-switch support. Runtime signals include extcon transitions for VBUS/ID changes, USB role changes, optional power_supply `USB_TYPE` updates, and PMIC IRQ handling without repeated unhandled interrupts.
