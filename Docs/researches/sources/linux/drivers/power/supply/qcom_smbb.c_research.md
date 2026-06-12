# Research: sources/linux/drivers/power/supply/qcom_smbb.c

## Purpose

This file implements the power-supply driver for Qualcomm SMBB charger hardware in PM8226/PM8941 PMICs. It manages a single-cell Li-ion charger with USB input, optional DC input, battery status reporting, hardware charge limits, temperature range selection, extcon USB notification, and an OTG VBUS regulator.

## Important APIs/Data Structures

- `struct smbb_charger` is the central state object. It stores the PMIC base address, parent regmap, cached status bits, parsed charge attributes, three `power_supply` objects, an extcon device, and the OTG regulator descriptor/device.
- `enum smbb_attr` indexes configurable limits such as battery safe/max current, USB/DC input current, safe/max voltage, weak battery voltage, detection voltage, and minimum input voltage.
- `smbb_charger_attrs[]` maps each attribute to a DT property name, PMIC register, safe register, unit conversion helper, and min/max range.
- `smbb_charger_attr_parse()`, `smbb_charger_attr_write()`, and `smbb_charger_attr_read()` are the main configuration helpers. They convert micro-units to hardware selectors, clamp against safe registers where applicable, and cache the resolved value.
- `bat_psy_desc`, `usb_psy_desc`, and `dc_psy_desc` expose battery, USB input, and DC input power supplies.
- `smbb_chg_otg_ops` exposes the USB OTG boost enable bit through the regulator framework.

## Control Flow

`smbb_charger_probe()` allocates `struct smbb_charger`, obtains the parent PMIC regmap, reads the `reg` base address, validates the hardware revision, parses all charger attributes, registers the battery and USB power supplies, registers an extcon device, optionally registers the DC power supply, requests all named IRQs, registers the OTG regulator, programs JEITA temperature range, and finally applies the fixed charger setup sequence.

IRQ handlers are the live state path. Each named IRQ calls `smbb_set_line_flag()` or reads temperature status, updates `chg->status` under `statlock`, then calls `power_supply_changed()` for the affected supplies. USB valid IRQs also update `EXTCON_USB`.

Power-supply property reads are mostly cache-backed. USB/DC `ONLINE` uses `STATUS_CHG_GONE` plus the corresponding valid input bit, and battery status derives from charger-gone, valid input, charge-done, battery-temperature OK, fast-charge, and trickle-charge bits. Property writes update current or voltage limit registers through the attribute writer.

`smbb_charger_remove()` disables charging by clearing `CTRL_EN`.

## Dependencies

- Linux power-supply class for the battery, USB, and mains supplies.
- Parent SPMI/PMIC `regmap` supplied by the MFD/parent device.
- Device tree properties for the base `reg`, optional charge/current/voltage settings, `qcom,disable-dc`, and `qcom,jeita-extended-temp-range`.
- Named platform IRQs: `chg-done`, `chg-fast`, `chg-trkl`, `bat-temp-ok`, `bat-present`, `chg-gone`, `usb-valid`, and `dc-valid`.
- Extcon provider support for reporting USB connection state.
- Regulator framework for `otg-vbus`.

## Integration Points

- Binds through OF compatibles `qcom,pm8226-charger` and `qcom,pm8941-charger`.
- Registers `smbb-bif` as a battery supply and supplies it from `smbb-usbin` and, unless disabled, `smbb-dcin`.
- The extcon state can feed USB role/connector consumers that listen for `EXTCON_USB`.
- The OTG regulator named `otg-vbus` can be consumed by USB role switching or host-mode logic.
- DT battery/charger properties are translated directly into PMIC register programming during probe.

## Risks

- `smbb_hw_lookup()` iterates until the conversion function exceeds the requested value; bad conversion functions or missing max enforcement would risk unbounded iteration, so the min/max checks in `smbb_charger_attr_write()` are important.
- IRQ line state is treated as authoritative at probe by invoking each handler before requesting it. Incorrect IRQ polarity or unavailable named IRQs can leave cached status wrong or fail probe.
- The status cache is updated from multiple IRQs; locking protects the bitfield, but property computations depend on all IRQs having fired or been primed.
- Safe-register clamping can silently lower requested current/voltage after warning; board DT values above safe limits do not fail if the attribute has a safe register.
- DC supply registration is conditional. Consumers expecting `smbb-dcin` must match the board's `qcom,disable-dc` setting.

## Test/Build Signals

- Build coverage comes from compiling the platform driver with power-supply, extcon, regmap, and regulator support enabled.
- Probe-time failure logs cover missing regmap, missing `reg`, unsupported revision, invalid DT limits, failed power-supply/extcon/regulator registration, and missing named IRQs.
- Runtime signals include `power_supply_changed()` events on all status IRQs and extcon state changes on USB valid transitions.
- Useful hardware tests include reading all exposed power-supply properties, writing USB/DC charge limits and battery current/voltage max, checking OTG regulator enable/disable, and verifying removal clears `SMBB_CHG_CTRL.CTRL_EN`.
