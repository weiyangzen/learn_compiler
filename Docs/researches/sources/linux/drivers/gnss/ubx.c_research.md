# Research: sources/linux/drivers/gnss/ubx.c

## Purpose
- Implements u-blox serial GNSS receiver support on top of the generic GNSS serial helper.
- Handles u-blox regulators and optional GPIO lines for safeboot and reset deassertion.

## Important APIs/Data Structures
- `struct ubx_data` stores the required `vcc` regulator.
- `ubx_set_power()` maps GNSS serial PM states to `vcc` enable/disable.
- `ubx_probe()` allocates a `gnss_serial`, sets GNSS type `GNSS_TYPE_UBX`, acquires regulators and GPIOs, and registers the device.

## Control Flow
- Probe allocates helper/private state, installs `ubx_gserial_ops`, gets required `vcc`, optionally enables backup regulator `v-bckp`, deasserts safeboot and reset GPIOs, then registers with GNSS.
- Runtime and system PM are delegated through `gnss_serial_pm_ops`.
- Remove deregisters and frees the generic serial helper state.

## Dependencies
- Depends on serdev, regulator framework, GPIO descriptors, OF matching, GNSS core, and `serial.h`.
- Binds to OF compatible strings `u-blox,neo-6m`, `u-blox,neo-8`, and `u-blox,neo-m8`.

## Integration Points
- Uses the common GNSS serial transport for UART data and character-device handling.
- Supplies vendor-specific power control and initial GPIO line states.

## Risks
- Required `vcc` regulator must be present.
- Optional backup regulator is enabled through a devm helper; failures other than absence abort probe.
- Safeboot/reset GPIO polarity is encoded as output-low deassertion and must match bindings/hardware wiring.

## Test/Build Signals
- Build success validates GPIO/regulator/GNSS serial helper use.
- Runtime signals include UBX type sysfs output, successful UART traffic, `vcc` toggling with open/PM, and safeboot/reset GPIOs initialized low.
