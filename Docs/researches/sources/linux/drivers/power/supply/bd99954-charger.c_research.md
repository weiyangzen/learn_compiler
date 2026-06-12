# Research: sources/linux/drivers/power/supply/bd99954-charger.c

## Purpose

This file implements the ROHM BD99954 charger driver as an I2C power-supply device. It initializes the charger into a known state from firmware battery information and device properties, exposes charger and battery-related properties through one `POWER_SUPPLY_TYPE_USB` supply, handles interrupts by refreshing cached chip state, and uses regmap fields defined in `bd99954-charger.h` to access a large register map cleanly.

## Important APIs and Data Structures

- `struct bd9995x_init_data` stores register-ready startup values for VSYS regulation, input current limits, trickle/pre/fast charge currents, charge voltage thresholds, recharge voltage, overvoltage limit, and termination current.
- `struct bd9995x_state` caches online state and key status registers.
- `struct bd9995x_device` stores the I2C client, regmap, all allocated regmap fields, chip id/revision, init data, cached state, power supply, and mutex.
- `bd9995x_power_supply_get_property()` implements all exposed power-supply reads.
- `bd9995x_get_chip_state()` reads key status fields and derives online state from VBUS/VCC detection bits.
- `bd9995x_irq_handler_thread()` acknowledges top-level and sub-interrupts, refreshes state, and notifies power-supply users.
- `bd9995x_fw_probe()` translates firmware battery info and required ROHM properties into register selectors using `linear_range`.

## Control Flow

Probe allocates state, initializes an I2C regmap with register-window support, allocates every regmap field from the header table, reads and validates the chip id, reads chip revision, registers the power supply early, reads firmware configuration, initializes hardware, registers a reset cleanup action, and requests the threaded IRQ.

Firmware probing first calls `power_supply_get_battery_info()` so generic battery properties can populate trickle current, precharge current, precharge voltage, termination current, recharge voltage, overvoltage limit, fast-charge current, and fast-charge voltage. It then reads mandatory device properties for VSYS regulation, VBUS input current limit, and VCC input current limit. Each value is converted to a selector with `linear_range_get_selector_low_array()`, warning when the exact value is unsupported but a lower value can be used.

Hardware initialization resets the chip, writes a fixed sequence of mode bits and firmware-derived limits, enables charging, disables watchdogs, configures interrupt masks for INT1 through INT7, disables power save, and caches initial state. The IRQ handler masks INT0, acknowledges active top-level and substatus bits, restores the mask, rereads state, and calls `power_supply_changed()`.

## Dependencies

The driver depends on I2C, regmap and regmap fields, regmap range windows, linear-range helpers, firmware properties, power-supply battery-info helpers, threaded IRQs, and the local `bd99954-charger.h` register contract. The OF compatible is `rohm,bd99954`, and the driver currently rejects other BD9995x chip IDs despite defining BD99955 and BD99956 IDs in the header.

## Integration Points

The registered power supply is `bd9995x-charger`. It exposes charger properties such as manufacturer, status, online, constant charge current, average charge, current limit, charge voltage, and termination current, plus battery properties routed through charger measurements: present, voltage, current, charge type, health, temperature, technology, and model name. Firmware must provide a monitored battery node usable by `power_supply_get_battery_info()` and ROHM-specific properties `rohm,vsys-regulation-microvolt`, `rohm,vbus-input-current-limit-microamp`, and `rohm,vcc-input-current-limit-microamp`.

## Risks

The driver resets and fully reinitializes the charger at probe, so bootloader or firmware charger setup is not preserved. Some property semantics are acknowledged as imperfect, especially `CONSTANT_CHARGE_CURRENT_MAX`, which returns a programmed safety limit rather than the generic battery-info target current. The IRQ handler intentionally uses broad refresh logic rather than precise event decoding; this is simpler but depends on low interrupt rates. The probe accepts only `BD99954_ID`; extending to BD99955/BD99956 needs explicit validation. Mandatory firmware properties cause probe failure if absent.

## Test and Build Signals

Build coverage should include the local header, I2C, regmap range support, regmap fields, linear ranges, power-supply battery-info, and OF matching. Runtime tests should verify chip-id rejection, required firmware-property failures, selector rounding warnings, chip reset completion, hardware initialization register writes, IRQ masking/ack/unmask behavior, state refresh and online detection from VBUS/VCC bits, unit scaling for voltage/current/temperature properties, and power-supply notifications on interrupts.
