# Research: sources/linux/drivers/regulator/pwm-regulator.c

## Purpose
This platform driver exposes a PWM-controlled voltage regulator. It supports either a discrete voltage-to-duty-cycle table or a continuous voltage range mapped linearly onto PWM duty cycle, with an optional enable GPIO.

## Important APIs/Data Structures
`struct pwm_regulator_data` stores the PWM device, optional voltage table, continuous-mode mapping data, regulator descriptor, cached selector state, and optional enable GPIO. `struct pwm_voltages` maps a voltage to a percentage duty cycle. The driver has separate regulator ops for table mode and continuous mode.

## Control Flow
`pwm_regulator_probe()` requires a device-tree node, allocates state, copies the base descriptor, chooses table or continuous initialization based on the `voltage-table` property, reads regulator init data, obtains the PWM, obtains optional `enable` GPIO with boot/always-on-aware initial state, adjusts PWM config, applies boot-on-safe duty if needed, and registers the regulator. Table mode sets duty cycles by selector and caches the current selector. Continuous mode computes voltage from duty cycle and duty cycle from requested voltage using constraints.

## Dependencies
The driver depends on platform devices, PWM framework APIs, optional GPIO descriptors, OF regulator init data, and regulator core helpers. Continuous mode depends on regulator constraints providing valid min and max voltages.

## Integration Points
The OF compatible is `pwm-regulator`. Device tree may provide `voltage-table`, `pwm-dutycycle-range`, `pwm-dutycycle-unit`, regulator constraints, a PWM specifier, and an optional `enable-gpios` property. Consumers interact through normal regulator voltage and enable APIs.

## Risks
`pwm_regulator_voltage_table_ops` repeats `.get_voltage_sel`. Continuous mode divides by `diff_uV` and `diff_duty`, so invalid or equal min/max constraints or equal duty endpoints can cause bad arithmetic. Table mode initializes cached state only if the current PWM duty exactly matches a table entry. `pwm_regulator_set_voltage()` uses `req_min_uV` and relies on the regulator core to supply a valid requested range.

## Test/Build Signals
Build with PWM, GPIO, OF, and REGULATOR support. Runtime tests should cover table and continuous modes, inverted duty-cycle mapping, optional enable GPIO behavior, boot-on and always-on initial states, current PWM state recovery, and regulator registration failure paths for invalid voltage-table or duty-cycle properties.
