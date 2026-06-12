# Research: sources/linux/drivers/hwmon/qnap-mcu-hwmon.c

## Purpose
This platform driver exposes fan PWM, fan RPM, and temperature sensors from QNAP MCU devices through hwmon, and can register the fan as a thermal cooling device when firmware supplies cooling levels.

## Important APIs/Data Structures
- `struct qnap_mcu_hwmon` stores the parent MCU handle, PWM bounds, optional fan fwnode, cooling levels/state, cooling device, and hwmon chip info.
- MCU command helpers call `qnap_mcu_exec()` or `qnap_mcu_exec_with_ack()` for RPM, PWM, PWM writes, and temperature.
- `qnap_mcu_hwmon_get_cooling_data()` reads child node `fan-0` and its `cooling-levels` property.
- Thermal callbacks translate cooling states to PWM values.

## Control Flow
Probe retrieves the parent `struct qnap_mcu` and variant data, records PWM min/max, sets PWM to maximum, reads optional cooling data, initializes the current fan state, registers hwmon, and registers a thermal cooling device only if valid cooling levels exist. Hwmon reads issue MCU commands and validate echoed command prefixes. Hwmon writes clamp nonzero PWM values within variant bounds before sending them to the MCU.

## Dependencies
The driver depends on the QNAP MCU MFD API, platform device data from the parent, firmware node properties, hwmon, and optional thermal framework integration.

## Integration Points
It is instantiated as `platform:qnap-mcu-hwmon` by the parent MFD. Hwmon exposes PWM, fan, and temp channels. Thermal integration uses the `fan-0` node rather than the hwmon platform node when registering cooling.

## Risks
Command formats include apparent hard-coded fan ID `0`, so multi-fan devices are not represented. Reply validation checks only command echo bytes and then trusts fixed payload offsets. Temperature masks bit 7 because its meaning is unknown. Probe drives the fan to maximum PWM immediately.

## Test/Build Signals
Build should include the QNAP MCU MFD header and thermal optional paths. Runtime tests should verify command/reply handling, PWM clamping, malformed cooling-level rejection, absence of fan child node, thermal state mapping, and error propagation from MCU execution helpers.
