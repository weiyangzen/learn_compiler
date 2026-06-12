# Research: sources/linux/drivers/hwmon/lan966x-hwmon.c

## Purpose
`lan966x-hwmon.c` provides hwmon support for Microchip LAN966x hardware monitoring blocks. It exposes PVT temperature, fan RPM, PWM duty, and PWM frequency.

## Important APIs and Data Structures
- `poly_N_to_temp` encodes the ADC-to-temperature polynomial in integer-friendly form for millidegree Celsius output.
- Register constants describe PVT sensor config/status and fan PWM/count registers.
- `struct lan966x_hwmon` stores PVT and fan regmaps, an enabled clock handle, and cached clock rate.
- `lan966x_hwmon_ops` implements read/write/visibility for temp, fan, and PWM channels.
- `lan966x_init_regmap()` maps named platform resources into 32-bit MMIO regmaps.

## Control Flow
Probe allocates state, enables the device clock, records the clock rate, maps named `pvt` and `fan` resources into regmaps, enables continuous PVT sampling with a clock divider targeting about 1.2 MHz, registers a cleanup action to disable sampling, and creates the hwmon device.

Temperature reads fetch `PVT_SENSOR_STAT`, require `SENSOR_STAT_DATA_VALID`, and evaluate the polynomial on the 10-bit data field. Fan reads fetch pulse counts per second from `FAN_CNT` and assume two pulses per revolution. PWM duty reads/writes access `FAN_CFG_DUTY_CYCLE`; PWM frequency reads/writes translate between requested frequency and the hardware divider using the system clock and the documented-plus-corrected `pwm_freq + 1` formula.

## Dependencies
- Platform driver and OF match for `microchip,lan9668-hwmon`.
- Clock framework through `devm_clk_get_enabled()` and `clk_get_rate()`.
- MMIO regmap, bitfield helpers, polynomial helper, and hwmon `with_info`.

## Integration Points
- Device tree must provide named MMIO resources `pvt` and `fan`.
- Exposes `temp1_input`, `fan1_input`, `pwm1`, and `pwm1_freq`.
- Registers chip thermal-zone capability through `HWMON_C_REGISTER_TZ`.
- PVT sampling is disabled automatically by a devm action on driver detach or failed probe after enablement.

## Risks
- Polynomial conversion is hardware-specific; integer factor redistribution must preserve range and precision.
- Temperature reads can return `-ENODATA` until the valid bit is set.
- Fan RPM assumes two pulses per revolution; boards with different fan tach outputs will report scaled values.
- PWM frequency math relies on actual clock rate and clamps divider values, so requested values can be rounded.

## Test and Build Signals
- Build requires platform, OF, clock, regmap-mmio, polynomial, bitfield, and hwmon support.
- Runtime tests should verify named resource lookup, PVT enable/disable, temperature valid-bit handling, fan RPM scaling, PWM duty bounds, and frequency round-trip behavior.
