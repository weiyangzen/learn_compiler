# Research: sources/linux/drivers/extcon/extcon-rt8973a.c

## Purpose
This file implements the Richtek RT8973A MUIC extcon driver. It initializes the MUIC over I2C/regmap, decodes ADC and device-type registers into USB/host/charger/jig states, switches the DM/DP path when needed, and publishes extcon cable state.

## Important APIs/Data Structures
- `struct rt8973a_muic_info` stores the I2C/regmap state, extcon device, regmap IRQ chip data, IRQ flag booleans, register initialization table, auto-config state, mutex, and delayed boot detection work.
- `struct reg_data` describes masked initialization writes to bring up the MUIC.
- `rt8973a_extcon_cable[]` exposes USB, USB host, SDP/DCP charger, and jig extcon IDs.
- `rt8973a_muic_irqs[]`, `rt8973a_irqs[]`, and `rt8973a_muic_irq_chip` define nested INT1/INT2 IRQ registration.
- `rt8973a_muic_set_path()` controls manual DM/DP routing unless auto-configuration mode is enabled.

## Control Flow
Probe requires an OF node, allocates state, initializes mutex/work/regmap, registers a regmap IRQ chip on `i2c->irq`, maps and requests each nested MUIC IRQ, allocates and registers the extcon device, schedules delayed detection after `DELAY_MS_DEFAULT`, and initializes the chip by reading device ID, applying `rt8973a_reg_data[]`, and detecting whether auto-config mode is enabled.

The IRQ handler maps virq to a MUIC IRQ and sets one of `irq_attach`, `irq_detach`, `irq_ovp`, or `irq_otp`. Work then runs under the mutex and calls `rt8973a_muic_cable_handler()` with the corresponding event. Attach events read the current cable type; detach and protection events reuse a static previous cable type and report detached state.

Cable detection reads `RT8973A_REG_ADC` and `RT8973A_REG_DEV1`. Open ADC plus DEV1 USB bits becomes USB device; open ADC plus DCP bits becomes charger; ADC OTG becomes USB host; factory USB/UART modes become jig; unsupported audio/reserved/unknown accessories are logged or ignored. USB device also sets `EXTCON_CHG_USB_SDP`.

## Dependencies
- `extcon-rt8973a.h` for register, bit, and IRQ definitions.
- I2C, regmap, regmap IRQ, IRQ domain, mutex, and workqueue APIs.
- Extcon provider APIs.
- OF match data and PM sleep IRQ wake support.

## Integration Points
- Binds as I2C driver `rt8973a` with OF compatible `richtek,rt8973a-muic`; registered through `subsys_initcall()`.
- Publishes extcon state to USB host/device, charger, and jig consumers.
- Uses nested regmap IRQs so the single physical INT line fans out to named MUIC events.
- Suspend/resume enables and disables wake on the top-level I2C IRQ.

## Risks
- `prev_cable_type` is a static function variable, not per-device state, so multiple RT8973A instances would share detach history.
- Error paths after `regmap_add_irq_chip()` may return without deleting the IRQ chip for some later probe failures.
- Only attach, detach, OVP, and OTP are acted on; charger detection and other INT bits are logged as unhandled.
- Manual path switching is skipped in auto-config mode, so extcon state and hardware routing rely on chip behavior being consistent.
- Protection events detach only the previous extcon cable and may not clear multiple simultaneously asserted extcon states.

## Test/Build Signals
- Build requires extcon provider, regmap I2C, and the local RT8973A header.
- Runtime signals include readable device ID, successful regmap IRQ registration, successful virq mapping for all `rt8973a_muic_irqs[]`, extcon registration, and delayed cold-plug detection.
- Test cases should cover USB device, USB host/OTG, DCP charger, factory USB/UART jig modes, open/unknown/audio ADC values, attach/detach sequencing, OVP/OTP forced detach, auto-config mode, and suspend wake IRQ behavior.
