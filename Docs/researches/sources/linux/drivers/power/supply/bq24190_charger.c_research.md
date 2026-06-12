# Research: sources/linux/drivers/power/supply/bq24190_charger.c

## Purpose

This file implements the TI bq24190-family charger driver for bq24190, bq24192, bq24192i, bq24193, bq24196, bq24296, and bq24297 chips. It registers a primary USB charger power supply and, unless suppressed by firmware, a deprecated battery-class power supply. It handles charger configuration, fault/status reporting, USB OTG/extcon reporting, optional 5 V VBUS regulator control, runtime PM, suspend/resume reset/reconfiguration, and IRQ-driven state updates.

## Important APIs/Data Structures

- `struct bq24190_dev_info` is the main driver state. It stores I2C and device pointers, extcon device, charger and battery power supplies, input-current delayed work, model name, initialized/IRQ flags, OTG state, charge type, configured current/voltage limits, cached fault and system-status registers, watchdog field, and chip-specific operations.
- `struct bq24190_chip_info` captures variant differences: charge-current table size, optional regulator descriptor, chip identification function, charge-config writer, OTG VBUS writer, NTC fault mask, and NTC status decoder.
- Register definitions cover input source control, power-on config, charge current, precharge/termination, charge voltage, timer/termination, thermal regulation, misc control, system status, fault, and vendor/part/revision status.
- Table mappings include input-current limit, charge current, charge voltage, and thermal regulation values.
- `bq24190_read()`, `bq24190_write()`, `bq24190_read_mask()`, `bq24190_write_mask()`, `bq24190_get_field_val()`, and `bq24190_set_field_val()` are the SMBus register API.
- `bq24190_charger_desc` and `bq24190_battery_desc` define the power-supply property surfaces. The charger includes writeable charge type, online, input current limit, constant charge current/voltage, precharge/termination current, and thermal alert properties.
- Optional regulator support provides `bq24190_vbus_desc` or `bq24296_vbus_desc` with enable/disable/is_enabled ops for OTG VBUS.

## Control Flow

`bq24190_probe()` checks SMBus byte-data support, allocates `struct bq24190_dev_info`, resolves chip info through `i2c_get_match_data()`, initializes delayed work and runtime PM, allocates/registers an extcon device, registers the charger power supply, optionally registers the deprecated battery power supply, reads battery/firmware configuration with `bq24190_get_config()`, initializes hardware with `bq24190_hw_init()`, configures extcon OTG state, requests the falling-edge IRQ, optionally registers the VBUS regulator, enables IRQ wake, and releases runtime PM.

Hardware initialization verifies the part number through a variant-specific `check_chip()`, optionally performs a register reset unless `disable-reset` is set, disables the watchdog to keep host mode, applies configured system minimum voltage, precharge current, termination current, charge current, and regulation voltage, then caches the system-status register.

IRQ handling runs in `bq24190_irq_handler_thread()`. It resumes the device, calls `bq24190_check_status()`, and autosuspends. `bq24190_check_status()` reads system-status and fault registers, handles latched fault behavior by rereading faults, filters one disconnect-related input fault, updates cached registers, raises `power_supply_changed()` for charger and battery as appropriate, and updates extcon USB state.

Power-supply get/set paths resume the device through runtime PM, perform register reads/writes, and autosuspend afterward. System suspend resets the chip; resume clears cached fault/status state, resets/reconfigures the chip, rereads status, and notifies userspace.

## Dependencies

- I2C SMBus byte-data operations.
- Linux power-supply framework for charger/battery devices, battery info parsing, supplier notifications, and property I/O.
- Runtime PM and system sleep PM.
- Extcon provider for USB/OTG state reporting.
- Optional regulator framework for the 5 V boost/VBUS regulator.
- Workqueue helpers for delayed input-current-limit work.
- `linux/power/bq24190_charger.h` for platform-facing definitions.

## Integration Points

- The driver binds through I2C IDs and OF compatibles for bq24190, bq24192, bq24192i, bq24193, bq24196, bq24296, and bq24297.
- Firmware properties include `ti,system-minimum-microvolt`, `disable-reset`, and `omit-battery-class`; battery-node properties provide precharge current, charge termination current, constant charge current max, and constant charge voltage max.
- Userspace integrates through `bq24190-charger` and optional `bq24190-battery` power supplies. The battery power supply emits a deprecation warning.
- OTG state is exposed through extcon and, when regulator support is enabled, a `usb_otg_vbus` regulator.
- IRQ wake makes charger events a wake source.

## Risks

- The fault register is latched, so correct health reporting depends on `bq24190_check_status()` preserving the right value while still clearing stale faults.
- The deprecated battery power-supply class remains present by default; compatibility expectations may constrain cleanup.
- The charger is reset on suspend and remove unless `disable-reset` prevents the explicit reset path in init. Suspend/resume correctness depends on reliably replaying configuration.
- OTG VBUS and charge type share charge configuration bits. The driver delays charge-type programming while OTG boost is enabled, which can surprise tests that expect immediate register updates.
- Variant-specific masks for bq24296/bq24297 differ from bq24190-class chips; using the wrong match data corrupts chip detection and charge control.
- Runtime PM wraps property accesses, so failures in resume paths surface as property read/write errors.

## Test/Build Signals

- Build signals include `CONFIG_POWER_SUPPLY`, `CONFIG_I2C`, `CONFIG_PM`, `CONFIG_EXTCON`, and optional `CONFIG_REGULATOR` and `CONFIG_SYSFS`.
- Probe tests should cover IRQ absence failure, extcon registration, optional battery-class omission, chip-ID mismatches, and `disable-reset`.
- Property tests should verify charger status, health, online, charge type, currents, voltages, temp alert, and battery compatibility properties.
- PM tests should verify suspend reset, resume reconfiguration, runtime resume status checking, and IRQ wake behavior.
- Hardware/register tests should cover both bq24190-style and bq24296-style charge config, NTC masks, OTG VBUS enable/disable, and current/voltage lookup-table boundaries.
