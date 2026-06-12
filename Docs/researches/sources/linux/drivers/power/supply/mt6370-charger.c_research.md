# Research: sources/linux/drivers/power/supply/mt6370-charger.c

## Purpose
This file implements the MediaTek MT6370 charger driver. It exposes charger state and programmable charge parameters through power_supply, provides a USB OTG VBUS regulator, runs BC1.2 attach detection, and handles an MIVR recovery workaround using an IIO ADC reading.

## Important APIs/Data Structures
`struct mt6370_priv` stores the device, parent regmap, allocated `regmap_field` handles, IIO ADC array, power_supply, regulator, ordered workqueue, BC1.2 work, delayed MIVR work, IRQ numbers, attach state, and cached USB type. `enum mt6370_chg_reg_field` names the hardware bitfields, while `mt6370_chg_fields[]` binds each field to a register range and optional `linear_range`.

The power_supply callbacks are `mt6370_chg_get_property`, `mt6370_chg_set_property`, and `mt6370_chg_property_is_writeable`. The regulator callbacks use `mt6370_chg_otg_ops` and `mt6370_chg_otg_rdesc`, including optional enable GPIO parsing in `mt6370_chg_otg_of_parse_cb`.

## Control Flow
Probe obtains the parent regmap, allocates all regmap fields, gets all IIO ADC channels, registers the OTG regulator and USB power_supply, initializes mutex/workqueue/work items, applies charger defaults, registers three named IRQs, and checks initial power-ready state.

Property reads use regmap-field helpers to report online state, status, charge type, programmed currents and voltages, and cached USB type. Property writes update online state or charger register fields. `ONLINE` writes do not directly flip a hardware bit; they update the driver's attach state and queue BC1.2 work.

Attach handling has multiple stages. UVP events call `mt6370_chg_pwr_rdy_check()`, which ignores OTG mode and converts opposite UVP status into an online set_property call. BC1.2 work enables USB charger detection when waiting, reads USB status when detection is complete, maps it to SDP/DCP/CDP/unknown, and notifies the power_supply. The MIVR IRQ disables itself, keeps the device awake, schedules delayed work, checks MIVR state and IBUS, toggles CFO if current is below 100 mA, then re-enables the IRQ.

## Dependencies
The driver depends on a parent regmap, platform IRQs named `attach_i`, `uvp_d_evt`, and `mivr`, IIO channels for ADC readings, power_supply, regulator framework regmap helpers, optional GPIO consumer support for OTG enable, workqueue helpers, runtime PM wakeup calls, and `linear_range`.

## Integration Points
The file integrates the MT6370 PMIC child device with `/sys/class/power_supply/mt6370-charger`, the regulator framework as `mt6370-usb-otg-vbus`, IIO ADC providers for IBUS, and platform interrupt routing. It uses `power_supply_set_property()` internally to reuse the online/attach transition path from IRQ context.

## Risks
The `mt6370_chg_field_set()` helper silently clamps most ranged values and uses a special high-selector path for MIVR, so exact requested limits may not be programmed. BC1.2 state depends on ordered workqueue sequencing and attach mutex protection; duplicate queued work is logged but not fatal. MIVR handling disables the IRQ until delayed work completes, so failure to run the work would suppress later MIVR interrupts. The IIO ADC channel array is indexed by a fixed hardware channel number, so provider ordering must match the driver assumption.

## Test/Build Signals
Build with MT6370 MFD/regmap, IIO, regulator, GPIO, and power_supply support. Runtime signals include power_supply registration, OTG regulator registration and optional GPIO enable behavior, online transitions from UVP events, USB type reporting after attach IRQs, MIVR IRQ wake/disable/re-enable behavior, successful IBUS ADC reads, and readable/writable charge-current and voltage sysfs attributes.
