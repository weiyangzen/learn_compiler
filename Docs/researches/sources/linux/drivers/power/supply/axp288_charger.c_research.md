# Research: sources/linux/drivers/power/supply/axp288_charger.c

## Purpose

This file implements the native charger driver for the X-Powers AXP288 PMIC used on Intel tablet-class systems. It registers a USB power supply named `axp288_charger` and exposes charger presence, online state, health, constant charge current and voltage, maximum firmware-defined charge limits, and VBUS input current limit. It coordinates PMIC charger registers with Intel ACPI quirks, extcon charger-type notifications, OTG/USB-host state, and AXP288 regmap IRQs.

## Important APIs and Data Structures

- `struct axp288_chrg_info` is the main state object. It stores platform device, regmap, regmap IRQ data, IRQ array, power supply, lock, OTG extcon state, charger cable extcon state, current/voltage settings and maximums, cached PMIC registers, and cache validity.
- `axp288_charger_set_cc()`, `axp288_charger_set_cv()`, and `axp288_charger_set_vbus_inlmt()` translate microamp/millivolt policy into PMIC register fields.
- `axp288_charger_usb_get_property()` and `axp288_charger_usb_set_property()` implement the power-supply API and protect cached state with `info->lock`.
- `axp288_charger_usb_update_property()` refreshes cached input status, operation mode, and backend control, blocking P-unit I2C access with `iosf_mbi_block_punit_i2c_access()`.
- Extcon workers handle charger-type current limits and OTG VBUS path control.

## Control Flow

Probe first refuses to bind unless platform ACPI quirks indicate the native AXP288 drivers should replace ACPI AC/battery drivers. It also checks `AXP20X_CC_CTRL` so devices that do not use the AXP288 charger/fuel gauge are skipped. Probe allocates state, obtains the AXP288 charger extcon, optionally obtains the USB-host extcon for ID/OTG state, initializes hardware registers, registers the power supply, sets up cable and OTG work with extcon notifiers, schedules initial work, and registers all charger IRQs.

Hardware initialization programs charge temperature thresholds, keeps charger output on after charge end, configures termination current, disables OCV-SOC curve calibration, applies an HP Pavilion x2 Type-C DMI workaround or otherwise sets Vhold to 4.4 V, then reads current charge voltage/current settings. The firmware-provided current and voltage are stored as both current values and maximum user-configurable limits.

Cable extcon work reads VBUS status. If VBUS is invalid it disables charging and notifies power-supply users. If VBUS is valid it selects an input-current limit from DMI quirk or SDP/CDP/DCP extcon state, writes the VBUS current limit, enables charging, invalidates cached properties, and sends a change event. OTG work tracks USB-host cable state and disables the VBUS path before host boost operation.

## Dependencies

The driver depends on ACPI quirks, DMI matching, AXP20x MFD regmap and regmap IRQs, extcon, power-supply core, platform devices, mutexes, workqueues, and Intel IOSF MBI access serialization. It uses AXP20x register constants even though the PMIC variant is AXP288.

## Integration Points

The platform device id is `axp288_charger`. It integrates with the extcon device named `axp288_extcon` for SDP/CDP/DCP charger detection and with `INT3496:00` or `intel-int3496` extcon for USB-host ID state. DMI quirks special-case HP Pavilion x2 Type-C variants by forcing a 3 A input limit and enabling VBUS path during initialization. The charger driver is paired operationally with `axp288_fuel_gauge.c`, and both consult the same ACPI quirk policy and `AXP20X_CC_CTRL` enable state.

## Risks

The driver contains platform-specific policy that can be unsafe if generalized blindly. The HP x2 Type-C workaround assumes no 5 V boost converter and unconditionally enables VBUS path. Firmware charge-current and charge-voltage values are treated as maximums; changing this behavior may allow settings that exceed board battery limits. Extcon state can be temporarily unknown while charger detection is in progress, so the cable worker intentionally bails until type is known. Cached register values are only refreshed every 60 seconds unless invalidated by IRQs or setters.

## Test and Build Signals

Build coverage requires ACPI, DMI, extcon, IOSF MBI, regmap, MFD AXP20x, and power-supply support. Probe tests should cover ACPI skip behavior, `CC_CTRL == 0` no-device behavior, missing extcon deferral/errors, and IRQ registration. Runtime tests should validate SDP/CDP/DCP current limits, HP x2 current-limit behavior, OTG VBUS path toggling, writable charge-current/voltage/input-current properties, cache invalidation after IRQs and extcon events, and power-supply notifications on charger plug/remove and charge-state interrupts.
