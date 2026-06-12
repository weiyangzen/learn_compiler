# Research: sources/linux/drivers/power/supply/mt6360_charger.c

## Purpose
This file implements the MediaTek/Richtek MT6360 charger power-supply driver. It exposes USB charger state, charge status/type, programmable charge currents and voltages, BC1.2 USB charger detection results, and an OTG VBUS regulator backed by MT6360 PMU registers.

## Important APIs/Data Structures
The central state is `struct mt6360_chg_info`, which holds the parent regmap, registered `power_supply`, OTG regulator, charger-detection mutex, VIN over-voltage threshold, BC1.2 state, cached USB type, and charger-detect work item. `mt6360_charger_desc` defines the USB `power_supply_desc`, and `mt6360_otg_rdesc` defines the `usb-otg-vbus` regulator.

Register programming uses MT6360 register/mask constants and `mt6360_chg_range[]`, a set of `linear_range` descriptors for MIVR, charge current, regulation voltage, input current limit, precharge current, and end-of-charge current. The main power_supply callbacks are `mt6360_charger_get_property`, `mt6360_charger_set_property`, and `mt6360_charger_property_is_writeable`.

## Control Flow
Probe allocates `mt6360_chg_info`, reads optional `richtek,vinovp-microvolt`, obtains the parent regmap, initializes charger hardware, registers the power_supply, registers `attach_i` and `chrdet_ext_evt` IRQs, registers the OTG regulator, and schedules initial charger-detect work.

Property reads translate regmap fields into power_supply values. `ONLINE` reads `FOD_STAT.CHRDET_EXT`; `STATUS` combines charger-detect state with `CHG_STAT`; `CHARGE_TYPE` distinguishes trickle versus fast charging using `VBAT_LVL`; current/voltage properties use `linear_range_get_value`. Property writes convert requested micro-unit values back to selector fields and update the relevant PMU registers.

Charger-detect events are split between VBUS presence and BC1.2 attach. VBUS changes enable or disable `USBCHGEN`, update `bc12_en`, clear USB type on detach, and notify the power_supply. Attach IRQs read `USB_STATUS1`, map hardware charger type to SDP/CDP/DCP/unknown, and notify userspace if the type changed.

## Dependencies
The driver depends on the platform device created by the MT6360 MFD parent, a parent regmap, named IRQs `attach_i` and `chrdet_ext_evt`, the power_supply class, regulator framework regmap helpers, device properties, `devm_work_autocancel`, and `linear_range`.

## Integration Points
It integrates with userspace through `/sys/class/power_supply/<device>/` attributes, with consumers of the OTG VBUS regulator through the regulator framework, and with the MT6360 parent through shared PMU regmap access. `power_supply_changed()` ties hardware IRQs into the common power_supply notification path.

## Risks
The register field for `mt6360_charger_set_mivr()` writes `MT6360_VMIVR_MASK` to `MT6360_PMU_CHG_CTRL3`, while the getter reads MIVR from `CHG_CTRL6`; if this is not intentional, input-voltage-limit writes will touch the wrong register. BC1.2 state is guarded by `chgdet_lock`, but attach and VBUS IRQ ordering can still expose transient unknown USB types. Linear selector conversion clamps requests to supported ranges, so callers may not get the exact requested micro-unit value. IRQ trigger flags and named IRQ availability must match the platform data.

## Test/Build Signals
Build with the MT6360 MFD/regmap, regulator, and power_supply dependencies enabled. Runtime signals include successful probe, visible USB power_supply attributes, valid OTG regulator registration, `ONLINE` toggling on VBUS attach/detach, USB type changing after BC1.2 detection, charge-current/voltage attributes round-tripping through regmap, and `power_supply_changed()` uevents on attach/detach.
