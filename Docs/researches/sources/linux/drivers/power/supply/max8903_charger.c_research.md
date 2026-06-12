# Research: sources/linux/drivers/power/supply/max8903_charger.c

## Purpose

This platform driver controls a MAX8903 charger through GPIOs. It exposes a single power_supply whose type changes among mains, USB, and battery depending on detected inputs, and reports charging status, online state, and fault health.

## Important APIs and Data Structures

`struct max8903_data` contains the device, power_supply, mutable power_supply descriptor, GPIO descriptors, and cached fault/USB/adapter state. GPIOs include required power-good inputs (`dok` or `uok`) and optional charger enable (`cen`), charge status (`chg`), fault (`flt`), current-limit mode (`dcm`), and USB suspend (`usus`).

Property handling is in `max8903_get_property()`. IRQ handlers `max8903_dcin()`, `max8903_usbin()`, and `max8903_fault()` update cached state and, for input changes, update the descriptor type and call `power_supply_changed()`.

## Control Flow

Probe allocates state, calls `max8903_setup_gpios()` to acquire GPIOs and initialize enable/current-limit outputs from current input state, fills the mutable power_supply descriptor, registers the power_supply, and requests edge-triggered threaded IRQs for available DOK, UOK, and FLT GPIOs.

DC input changes prefer adapter mode, set DCM when available, and enable or disable CEN based on whether any input remains present. USB input changes update USB state and CEN but intentionally do not touch DCM. Fault IRQs update the cached health fault flag.

## Dependencies

The driver depends on the platform bus, GPIO descriptor API, IRQ support through `gpiod_to_irq()`, OF GPIO polarity configuration, and the power_supply class. It has no regmap or I2C dependency in this file.

## Integration Points

The binding is `maxim,max8903` and platform alias `max8903-charger`. Board integration is primarily through named GPIO lines with correct active-low/active-high flags. The power_supply descriptor type is mutated at runtime so user space can see mains vs USB vs battery state.

## Risks

GPIO polarity must be correct in DT; the driver assumes active-low DOK/UOK/FLT are already inverted by gpiolib. The comment says CEN is compulsory only if DOK is present, but the code uses non-optional `devm_gpiod_get(dev, "cen", ...)` unconditionally. Fault changes do not call `power_supply_changed()`, so health consumers may not be notified immediately. The optional `usus` GPIO is acquired but not used.

## Test and Build Signals

Build requires GPIO descriptor and power_supply support. Runtime testing should verify probe failure when neither DOK nor UOK exists, CEN/DCM initial levels for already-connected inputs, IRQ transitions for adapter and USB insertion/removal, descriptor type changes, and fault health reporting with the expected GPIO polarity.
