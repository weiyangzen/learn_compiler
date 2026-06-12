# Research: sources/linux/drivers/regulator/da9121-regulator.c

## Purpose

`da9121-regulator.c` is an I2C regulator driver for the DA9121/DA9122/DA9220/DA9217/DA913x/DA914x buck converter family. It supports one- and two-output variants, variant-specific current ranges, mode control, DT parsing, IRQ-to-regulator event notification, and regmap access filtering.

## Important APIs and Data Structures

- `struct da9121` stores device, delayed work, platform data, regmap, registered buck `rdev`s, persistent event masks, IRQ, and selected variant/subvariant IDs.
- `struct da9121_range` describes current-limit value/register ranges used for selector conversion.
- `struct da9121_variant_info` maps logical variant IDs to buck count, phase count, and current range.
- `da9121_current_field[]` and `da9121_mode_field[]` hold per-buck register/mask pairs.
- `struct status_event_data` plus `status_event_handling[]` define status/event/mask bits and regulator notifier events.
- `da9121_buck_ops` uses generic regmap enable/voltage helpers plus DA9121 current and mode functions.
- `local_da9121_regulators` maps variant IDs to one or two `regulator_desc` entries.
- Regmap access tables distinguish one-channel and two-channel readable/writeable ranges and optional GPIO-control volatility.

## Control Flow

Probe allocates `struct da9121`, stores platform data and the subvariant from match data, assigns a logical chip model, initializes the variant-appropriate regmap, verifies OTP device and variant IDs, masks all IRQs, registers regulators, and configures the IRQ path if the I2C client has an IRQ.

Model assignment maps compatible strings to a generic variant family, selects one-channel or two-channel regmap configuration, adjusts volatile ranges if `dlg,no-gpio-control` is present, initializes the regmap, and verifies that the detected device ID/VRC/MRC match the configured subvariant.

Regulator registration iterates the number of bucks supported by the selected variant and registers the corresponding descriptor. The OF parse callback counts regulators, optionally attaches a nonexclusive `enable` GPIO, rejects GPIO control conflicts with `dlg,no-gpio-control`, and can program per-buck ripple-cancel settings.

Current-limit reads and writes translate between hardware selectors and variant-specific microamp ranges. Setting a current limit is rejected when the regulator is enabled. Mode setters map regulator FAST/NORMAL/IDLE/STANDBY to DA9121 PWM, PWM shedding, auto, and PFM modes.

IRQ handling reads event and mask banks, checks each supported active event, sends regulator notifications for persistent faults, warns for unexpected power-good/GPIO/startup events, masks persistent events, clears handled events, and schedules delayed polling. The delayed work reads status banks and unmasks an event after its status clears.

## Dependencies

- I2C, regmap, regulator core, OF regulator parsing, GPIO descriptors, interrupts, and delayed workqueues.
- Register definitions from `da9121-regulator.h` and public platform data from `linux/regulator/da9121.h`.
- DT compatibles and properties including `dlg,no-gpio-control`, `enable-gpios`, `dlg,ripple-cancel`, and `dlg,irq-polling-delay-passive-ms`.

## Integration Points

- Registers as an I2C driver named `da9121` with multiple OF and I2C IDs.
- Exposes `buck1` and, for two-channel variants, `buck2` regulator nodes.
- Integrates regulator events with hardware IRQs and delayed polling to avoid interrupt storms from persistent faults.
- Uses generic regmap regulator helpers for enable and voltage selector operations.

## Risks

- `da9121_i2c_remove()` uses `i2c_get_clientdata()`, but probe does not visibly call `i2c_set_clientdata()` in this file, making remove-time cleanup dependent on framework behavior or a missing assignment.
- IRQ handling sends notifications through `chip->rdev[DA9121_IDX_BUCK1]` even for some events that identify buck 2, so event attribution should be checked.
- The OF parse callback condition around `of_property_read_u32(..., "dlg,ripple-cancel", ...)` appears inverted: it programs `ripple_cancel` when the property read fails.
- Current-limit writes are rejected while enabled; userspace or consumers must sequence disable/update/enable.
- Regmap access tables and descriptor arrays must stay aligned with variant buck count and register availability.

## Test and Build Signals

- Build with I2C, OF, GPIO consumer, regmap, workqueue, interrupt, and regulator support.
- Probe tests should cover every compatible, correct and incorrect OTP VRC/MRC values, and one- versus two-channel regmap tables.
- Regulator tests should cover voltage selector bounds, current-limit selector conversion, enabled-current-limit rejection, and all mode mappings.
- DT tests should validate `enable-gpios`, `dlg,no-gpio-control`, ripple-cancel, and IRQ polling delay bounds.
- IRQ tests should simulate OV, UV, OC, TEMP_WARN, and TEMP_CRIT events and verify masking, clearing, delayed unmasking, and notifier delivery.
