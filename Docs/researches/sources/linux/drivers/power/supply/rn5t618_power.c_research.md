# Research: sources/linux/drivers/power/supply/rn5t618_power.c

## Purpose

This file implements power-supply support for the Ricoh RN5T618 PMIC family. It exposes three supplies: a battery fuel gauge, a USB charger input, and an adapter/mains input. It reads fuel-gauge voltage/current/capacity/time estimates, reports charger status, exposes input current limits for USB and adapter paths, and notifies all supplies on PMIC charger interrupts.

## Important APIs/Data Structures

- `struct rn5t618_power_info` stores the parent `struct rn5t618`, platform device, registered battery/USB/adapter supplies, IIO channels for VUSB/VADP, and the optional charger IRQ.
- `rn5t618_battery_props[]`, `rn5t618_usb_props[]`, and `rn5t618_adp_props[]` define the exposed property surface.
- `rn5t618_battery_read_doublereg()` reads two-byte changing fuel-gauge registers repeatedly to reduce race risk.
- `rn5t618_decode_status()` maps PMIC charge-state values to power-supply status values.
- `rn5t618_battery_desc`, `rn5t618_adp_desc`, and `rn5t618_usb_desc` register the three supplies.

## Control Flow

`rn5t618_power_probe()` allocates state, obtains the parent MFD data, gets `vusb` and `vadp` IIO channels, checks whether the fuel gauge is enabled and enables it if needed, registers the battery, adapter, and USB power supplies, obtains the charger virtual IRQ from the parent's regmap IRQ data when available, and requests the threaded IRQ.

Battery property reads dispatch to helpers for status, present, voltage, current, capacity, temperature, time-to-empty, time-to-full, charge-control limit, full charge, and current charge. Charge current limit writes update `RN5T618_CHGISET` after range checks.

Adapter and USB property reads first read `RN5T618_CHGSTATE` to determine online state. They expose online, status, input current limit, and IIO voltage. USB additionally reports USB type on RC5T619 variants by decoding `RN5T618_GCHGDET`.

`rn5t618_charger_irq()` reads and clears charger interrupt reason registers, logs them at debug level, and calls `power_supply_changed()` for USB, adapter, and battery supplies.

## Dependencies

- Parent RN5T618 MFD data and regmap from `linux/mfd/rn5t618.h`.
- IIO channels named `vusb` and `vadp`.
- Optional parent regmap IRQ data for `RN5T618_IRQ_CHG`.
- Power-supply framework for all three supplies.
- Variant information from the parent MFD to enable RC5T619 USB type decoding.

## Integration Points

- The battery supply reports fuel-gauge values directly from PMIC registers and exposes a writable `CHARGE_CONTROL_LIMIT`.
- USB and adapter supplies represent separate PMIC input paths and expose independently writable input current limits.
- USB type detection integrates only for RC5T619 hardware via charger-detection register bits.
- Charger IRQs fan out to all registered supplies because one PMIC interrupt can affect battery, USB, and adapter status simultaneously.

## Risks

- The IIO channel acquisition treats `-ENODEV` as probe defer, which may defer indefinitely if channels are genuinely absent rather than late.
- Current limit comments warn that input current limits are not very accurate; the driver uses conservative formulas.
- USB type is unavailable on non-RC5T619 variants and returns `-ENODATA` when offline.
- Several IRQ reads/writes in `rn5t618_charger_irq()` ignore individual errors, so notification can happen even if clearing failed.
- Enabling a previously disabled fuel gauge can produce imprecise results until the hardware recalibrates.

## Test/Build Signals

- Build validates dependencies on the RN5T618 MFD header, IIO processed-scale API, regmap, interrupts, and power-supply class.
- Probe signals include missing IIO channels, failed power-supply registration, and fuel-gauge enable informational logs.
- Runtime tests should exercise battery property reads, USB/adapter voltage IIO reads, current limit write bounds, RC5T619 USB type decoding, and charger IRQ clearing/notification.
