# Research: sources/linux/drivers/extcon/extcon-sm5502.c

## Purpose
This file implements the Silicon Mitus SM5502-family MUIC extcon driver for SM5502, SM5504, and SM5703-compatible devices. It initializes the MUIC, decodes ADC and device-type registers into USB/host/charger states, switches internal DP/DM/VBUS paths, and reports state through extcon.

## Important APIs/Data Structures
- `struct sm5502_muic_info` stores device, extcon, I2C/regmap, selected chip type, regmap IRQ data, IRQ flags, work, mutex, and delayed cold-plug detection work.
- `struct sm5502_type` abstracts per-chip differences: IRQ lists, regmap IRQ chip, register initialization data, OTG DEV_TYPE1 signature, and IRQ parser.
- `struct reg_data` describes initial register writes and inversion semantics.
- `sm5502_extcon_cable[]` exposes USB, USB host, SDP charger, and DCP charger.
- `sm5502_muic_set_path()` writes manual DP/DM and VBUSIN switch fields in `SM5502_REG_MANUAL_SW1`.

## Control Flow
Probe requires OF match data, allocates state, selects the `sm5502_type`, initializes mutex/work/regmap, registers a devm regmap IRQ chip on the I2C IRQ, maps and requests each nested IRQ, registers extcon, schedules delayed cable detection after `DELAY_MS_DEFAULT`, and initializes the device by reading the device ID and writing the type-specific register defaults.

IRQ handling maps the virq to a chip-specific IRQ number, calls the type-specific parser to set attach/detach flags, and schedules work. The worker runs under the mutex and calls `sm5502_muic_cable_handler()` for attach or detach. The delayed boot worker forces an attach classification so already-present cables generate extcon state.

Cable classification reads the ADC register. Ground and open ADC values need `DEV_TYPE1` to distinguish OTG, USB device, and TA charger. USB device maps to `EXTCON_USB` plus `EXTCON_CHG_USB_SDP`, TA maps to `EXTCON_CHG_USB_DCP`, and OTG maps to `EXTCON_USB_HOST`. Unsupported ADC values are ignored with debug logging rather than treated as fatal.

## Dependencies
- `extcon-sm5502.h` for register, bit, switch, and IRQ definitions.
- I2C, regmap, regmap IRQ, IRQ domain, mutex, workqueue, and PM sleep APIs.
- Extcon provider APIs.
- OF match data for selecting SM5502 versus SM5504 behavior.

## Integration Points
- Binds as I2C driver `sm5502` with compatibles `siliconmitus,sm5502-muic`, `siliconmitus,sm5504-muic`, and `siliconmitus,sm5703-muic`.
- Registered at `subsys_initcall()` so MUIC extcon state can be available early.
- Publishes extcon states to USB host/device and charger consumers.
- Uses per-chip regmap IRQ chips so SM5502 and SM5504 interrupt layouts are handled through the same core flow.

## Risks
- `prev_cable_type` is a static local in the cable handler, so multiple instances would share detach history.
- The initialization inversion logic is non-obvious: some entries write the bitwise complement of `val`, while others write `val`; incorrect table edits can mask the wrong interrupts.
- Probe function name `sm5022_muic_i2c_probe` appears misspelled but is used consistently.
- Unsupported accessory types return success without extcon changes, which is intentional but can hide board-level detection gaps.
- The driver has no remove callback; cleanup relies on devm resources and driver core cleanup, while delayed work was initialized manually rather than with a devm delayed-work helper.

## Test/Build Signals
- Build requires the local SM5502 header, regmap I2C/IRQ support, and extcon provider support.
- Runtime signals include readable device ID, successful type match data, regmap IRQ chip registration, virq mapping for all type-specific IRQs, extcon registration, and delayed initial detection.
- Test cases should cover SM5502 and SM5504 IRQ layouts, USB device, DCP charger, OTG via ground/open ADC paths, attach/detach transitions, unsupported ADC values, register initialization values, and suspend wake IRQ enable/disable.
