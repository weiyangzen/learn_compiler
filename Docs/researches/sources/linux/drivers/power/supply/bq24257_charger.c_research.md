# Research: sources/linux/drivers/power/supply/bq24257_charger.c

## Purpose

This file implements the TI bq24250, bq24251, and bq24257 charger driver. It registers a USB charger power supply, initializes charge-current and voltage limits from firmware, monitors charger status/fault/power-good state, and optionally uses D+/D- charger type detection to autoset the input current limit after power insertion.

## Important APIs/Data Structures

- `struct bq24257_device` holds the I2C client, device, registered charger, chip info, regmap, per-field regmap handles, optional power-good GPIO, delayed input-current-limit work, initialization values, cached state, state mutex, and autoset flag.
- `struct bq2425x_chip_info` identifies the model name and chip enum for bq24250, bq24251, or bq24257.
- `enum bq24257_fields` names each register bitfield. `bq24257_reg_fields[]` maps those logical fields onto registers 1 through 7.
- Mapping tables translate firmware and property values into field indices for regulation voltage, charge current, termination current, input current limit, input over-voltage protection, and VINDPM.
- `struct bq24257_state` caches status, fault, and power-good state.
- `bq24257_field_read()` and `bq24257_field_write()` are the logical register field API built on regmap fields.
- `bq24257_power_supply_desc` exposes manufacturer, model, status, online, health, constant charge current/voltage, termination current, and input current limit.

## Control Flow

Probe validates SMBus byte-data support, allocates state, resolves chip info, initializes regmap and all regmap fields, reads required and optional firmware properties via `bq24257_fw_probe()`, disables input-current autoset for bq24250, optionally initializes delayed autoset work, optionally probes the `pg` GPIO, resets the chip, fixes the cached reset bit, initializes hardware, registers the power supply, and requests a threaded IRQ on both rising and falling edges.

`bq24257_hw_init()` disables the watchdog, writes configured charge current, regulation voltage, termination current, OVP, and VINDPM fields, caches current chip state, and either programs a fixed input current limit or enables/runs D+/D- detection. The autoset path reads loop status, input limit, and USB detection result, then chooses 500 mA or 2 A and clears D+/D- voltage.

`bq24257_irq_handler_thread()` reads the new state, compares it with cached state, handles power insertion/removal or key faults through `bq24257_handle_state_change()`, updates the cached state, and calls `power_supply_changed()`.

On remove and suspend, pending autoset work is canceled and the chip is reset to defaults. Resume drops the regcache region, restores the reset bit cache state, reruns hardware init, and notifies userspace.

## Dependencies

- I2C SMBus byte-data support.
- Regmap with `REGCACHE_MAPLE` and regmap fields.
- Power-supply core for registration and properties.
- GPIO consumer API for optional `pg` power-good input.
- IRQ support for charger state changes.
- Workqueues for delayed input-current-limit autoset.
- Firmware property APIs via OF/ACPI/device properties.

## Integration Points

- I2C IDs, OF compatibles, and ACPI IDs bind bq24250, bq24251, and bq24257 variants.
- Required firmware properties are `ti,charge-current`, `ti,battery-regulation-voltage`, and `ti,termination-current`.
- Optional firmware properties are `ti,current-limit`, `ti,ovp-voltage`, and `ti,in-dpm-voltage`. Omitting `ti,current-limit` enables autoset unless the chip is bq24250.
- Optional GPIO name `pg` supplies explicit power-good status; otherwise software infers power-good from fault state.
- The registered power supply is named `bq24257-charger` and supplies `main-battery`.
- Sysfs attributes expose OVP voltage, input DPM voltage, high-impedance enable, and system-off enable.

## Risks

- When no PG GPIO exists, power-good inference can be wrong if a non-input fault masks actual input loss.
- The autoset sequence assumes D+/D- detection results are valid after `BQ24257_ILIM_SET_DELAY`; timing-sensitive hardware may need validation.
- `bq24257_set_input_current_limit()` cancels delayed work only when autoset is enabled, so manual writes race with pending insertion handling if state transitions are frequent.
- The reset bit is special-cased in regcache because hardware always reads it as 1; incorrect cache behavior can cause repeated unintended resets.
- Remove and suspend reset the chip to defaults, relying on resume/probe to restore configuration.

## Test/Build Signals

- Build coverage should include `CONFIG_I2C`, `CONFIG_REGMAP_I2C`, `CONFIG_POWER_SUPPLY`, `CONFIG_GPIOLIB`, `CONFIG_OF`, `CONFIG_ACPI`, and sleep PM.
- Probe tests should cover missing required properties, optional-property defaults, bq24250 autoset disablement, PG GPIO defer/failure, and IRQ request failure.
- Functional tests should verify power-supply properties, writable input-current limit, health mapping for each fault code, autoset behavior for DCP/CDP/SDP/nonstandard ports, and power removal restoring default input limit.
- PM tests should verify suspend reset, resume regcache drop, hardware reinit, and userspace notification.
