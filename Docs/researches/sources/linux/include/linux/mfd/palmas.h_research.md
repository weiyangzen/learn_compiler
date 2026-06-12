# Research: sources/linux/include/linux/mfd/palmas.h

## Purpose
`palmas.h` is the central public interface for TI Palmas/TPS65917 multi-function PMIC support. It exposes chip IDs, feature flags, MFD-wide device state, platform-data shapes, regulator/resource/USB/GPADC metadata, IRQ numbers, register bases, register offsets, bit masks, and regmap convenience wrappers. Child drivers include this header to share a common view of the Palmas register map and to coordinate MFD subdevices such as regulators, RTC, GPIO, GPADC, USB detection, resources, LEDs, clocks, and charger-related blocks.

## Important APIs/Data Structures
The main data structure is `struct palmas`, which owns the parent `device`, up to `PALMAS_NUM_CLIENTS` I2C clients and regmaps, chip ID, feature flags, IRQ state, regmap IRQ chip data, PMIC driver data, child device pointers, and mux tracking fields for GPIO/LED/PWM pins. `is_palmas()`, `is_palmas_charger()`, and `PALMAS_PMIC_HAS()` encode chip and feature capability checks.

Regulator and PMIC data is described by `struct palmas_pmic_driver_data`, `struct palmas_regs_info`, `struct palmas_sleep_requestor_info`, `struct palmas_pmic_platform_data`, `struct palmas_reg_init`, and `struct palmas_pmic`. These connect logical regulator IDs to VSEL/control/tstep registers, sleep requestor IDs, optional OF matches, and per-regulator init settings such as warm-reset behavior, roof/floor control, sleep mode, and default voltage selector.

Other shared structures include `struct palmas_gpadc_platform_data`, `struct palmas_gpadc_calibration`, and `struct palmas_gpadc_result` for ADC users; `struct palmas_usb` and `struct palmas_usb_platform_data` for extcon/USB ID/VBUS handling; `struct palmas_resource`, `struct palmas_resource_platform_data`, and `struct palmas_clk_platform_data` for resource and clock assignment; and `struct palmas_platform_data` for board-level MFD configuration.

The exported helper APIs are `palmas_read()`, `palmas_write()`, `palmas_bulk_read()`, `palmas_bulk_write()`, `palmas_update_bits()`, `palmas_irq_get_virq()`, and `palmas_ext_control_req_config()`. The inline helpers translate a logical base plus register offset into a target slave regmap via `PALMAS_BASE_TO_SLAVE()` and `PALMAS_BASE_TO_REG()`.

## Control Flow
The header itself does not implement probing logic, but it defines the shared flow used by Palmas child drivers. The MFD core allocates and fills `struct palmas`, discovers chip identity, initializes regmaps and regmap IRQ data, then registers child devices that keep back-pointers to the same parent object. Child drivers call `palmas_read()` or related helpers with a module base such as `PALMAS_RTC_BASE`, `PALMAS_SMPS_BASE`, `PALMAS_USB_BASE`, or `PALMAS_GPADC_BASE`; the helper derives the I2C slave index and register address before dispatching to regmap.

Regulator setup flows through `struct palmas_pmic_driver_data`: the PMIC driver chooses the chip-specific regulator ID range and registration callbacks, consumes platform/init data, and programs control, VSEL, tstep, sleep, and external-requestor assignments. USB handling is event-oriented: IRQ IDs and optional GPIO descriptors feed the `struct palmas_usb` state machine, whose `linkstat` can become disconnected, VBUS, or ID. GPADC users share channel IDs, calibration data, current-source options, and conversion result containers.

## Dependencies
This header depends directly on Linux MFD-adjacent subsystems: I2C/regmap, regulator descriptors and init data, LED definitions, extcon, USB OTG, USB PHY companion interfaces, GPIO descriptors through embedded fields, delayed work through embedded fields, mutexes, notifier/IRQ infrastructure through regmap IRQ data, and common kernel integer/bit types. It does not include every type header itself; some types are expected to be visible through the included subsystem headers or through including translation units.

## Integration Points
The most important integration point is the logical register map: base constants partition the PMIC into RTC, validity/backup, SMPS, LDO, DVFS, resource, LED, interrupt, USB OTG, vibrator, GPIO, USB, GPADC, and trim regions. Child drivers must use the same base-plus-offset scheme so accesses land on the intended I2C client. The IRQ enums provide stable indices for regmap IRQ mappings and consumers that request virtual IRQs with `palmas_irq_get_virq()`.

Regulator integration uses `enum palmas_regulators`, `enum tps65917_regulators`, external requestor IDs, and assignment bitfields to connect regulator framework operations to Palmas/TPS65917 hardware. USB/extcon integration uses the USB state enum, USB IRQ event enum, IRQ fields, optional GPIO ID/VBUS inputs, and extcon device pointer. Platform data bridges non-DT board configuration into the same setup paths.

## Risks
The largest risk is incorrect logical-base arithmetic. `PALMAS_BASE_TO_SLAVE()` assumes the high byte of the base selects the I2C client, and `PALMAS_BASE_TO_REG()` masks the low byte; a wrong base or offset can silently access another slave/register. Register and bitmask definitions are extensive and chip-specific, so Palmas and TPS65917 variants must not be mixed without checking the chip ID and driver data range.

External-control requestor IDs and regulator IDs are positional ABI-like contracts between this header and child drivers. Reordering them would break array indexing and IRQ/regulator mapping. The USB and GPADC structures expose policy flags and hardware state; stale or mismatched platform data can leave wakeup, current-source, mux, or pin-controlled power behavior wrong at runtime.

## Test/Build Signals
Build coverage should come from MFD Palmas core plus child drivers that include this header: regulator, RTC, GPIO, GPADC/IIO, extcon/USB, resource, clock, and any charger-related Palmas users. Useful compile signals are type agreement around `struct palmas`, successful use of the inline regmap helpers, and no missing declarations for embedded subsystem types. Runtime signals include successful MFD probe, correct regmap IRQ registration, valid virtual IRQ lookup, regulator registration for the selected chip variant, GPADC conversion reads, RTC register access, and USB ID/VBUS event reporting.
