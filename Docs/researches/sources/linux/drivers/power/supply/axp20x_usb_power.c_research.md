# Research: sources/linux/drivers/power/supply/axp20x_usb_power.c

## Purpose

This file implements USB/VBUS power-supply reporting and control for multiple X-Powers PMIC variants: AXP192, AXP202, AXP221, AXP223, AXP717, and AXP813. It registers a USB-type power supply that reports VBUS presence, online state, health, input current limit, voltage limit, voltage/current ADC readings, and USB charger type where the PMIC exposes BC1.2 detection. It also handles PMIC variants where VBUS status IRQs are incomplete by polling while VBUS is offline.

## Important APIs and Data Structures

- `struct axp20x_usb_power` contains runtime state: device, regmap, optional regmap fields, power-supply pointer, variant data, IIO channels, delayed VBUS detection work, input-current clamp, cached status, online state, and IRQ array.
- `struct axp_data` describes each PMIC variant: descriptor, IRQ names, current-limit lookup table, regmap fields, polling need, VBUS polling callback, IIO configuration callback, and ADC register setup callback.
- `axp20x_usb_power_get_property()` is the common property reader for AXP19x/20x/22x/813.
- `axp717_usb_power_get_property()` handles AXP717-specific registers and scaling.
- `axp20x_usb_power_set_property()` and `axp717_usb_power_set_property()` implement writable voltage-min and input-current-limit settings, plus VBUS online disabling on variants with a disable bit.
- `axp20x_usb_power_poll_vbus()` and `axp717_usb_power_poll_vbus()` debounce and poll status changes via delayed work.

## Control Flow

Probe checks OF availability and parent MFD data, selects variant data, allocates state sized for the IRQ list, and creates required `regmap_field` objects. It parses optional `input-current-limit-microamp`, initializes delayed work, enables VBUS monitoring where available, configures IIO or raw ADC access depending on `CONFIG_AXP20X_ADC`, enables USB BC detection where a field exists, registers the power supply, requests all named VBUS IRQs, and starts polling immediately if the variant needs offline VBUS polling.

IRQ handling is intentionally small: every VBUS-related interrupt calls `power_supply_changed()` and schedules delayed work after a 50 ms debounce. Polling reads status, compares against cached state, emits `power_supply_changed()` on transitions, re-enables BC1.2 detection when cable presence changes, updates `old_status` and `online`, and reschedules itself only while offline for variants requiring polling.

Property reads either decode regmap fields or raw registers. Common voltage/current ADC reads prefer IIO scaled reads when `CONFIG_AXP20X_ADC` is enabled, otherwise they read PMIC ADC registers directly with fixed LSB scaling. Current-limit values are decoded through variant lookup tables, with invalid table entries possible. USB type maps BC detection field values to SDP, CDP, DCP, or unknown.

## Dependencies

The driver depends on the AXP20x MFD regmap and regmap IRQ controller, Linux power-supply core, regmap fields, IIO consumers or AXP20x raw ADC helpers, delayed work, device properties, and OF matching. PM suspend/resume support is guarded by `CONFIG_PM_SLEEP`.

## Integration Points

Supported compatibles are `x-powers,axp192-usb-power-supply`, `x-powers,axp202-usb-power-supply`, `x-powers,axp221-usb-power-supply`, `x-powers,axp223-usb-power-supply`, `x-powers,axp717-usb-power-supply`, and `x-powers,axp813-usb-power-supply`. IRQ names include `VBUS_PLUGIN`, `VBUS_REMOVAL`, `VBUS_VALID`, `VBUS_NOT_VALID`, and `VBUS_OVER_V` depending on variant. IIO channel names are `vbus_v` and, for common ADC variants, `vbus_i`. User space sees the supply name `axp20x-usb`.

## Risks

The meaning of VBUS path selection differs across PMIC generations; the code only exposes `ONLINE` writes when a disable bit is present to avoid unsafe semantics. BC1.2 detection can race with user-set current limits, so the setter disables BC detection before writing the current limit. Polling is deliberately kept at 50 ms to avoid MUSB VBUS timing issues; increasing it can break USB behavior. Current-limit lookup tables contain `-1` sentinel-like unsupported values, so callers and tests must handle rejected or clamped settings carefully.

## Test and Build Signals

Build should cover `CONFIG_AXP20X_ADC` enabled and disabled, because the code switches between IIO and raw ADC register reads. Runtime tests should verify probe deferral for missing IIO channels, current-limit table decoding and clamping by `input-current-limit-microamp`, BC1.2 USB type reporting, VBUS plug/remove IRQ notifications, offline polling on AXP221/AXP223/AXP813, AXP717 overvoltage health and fault clearing, and suspend wake from `VBUS_PLUGIN`.
