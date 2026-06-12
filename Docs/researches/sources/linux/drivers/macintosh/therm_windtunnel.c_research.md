# Research: sources/linux/drivers/macintosh/therm_windtunnel.c

## Purpose
`therm_windtunnel.c` implements fan control for the PowerMac G4 "windtunnel" thermal design using a DS1775 CPU thermostat and ADM1030 fan controller.

## Important APIs/Data Structures
- Global state `x` stores I2C clients, thermal readings, saved fan registers, control thread, platform device, and hysteresis indices.
- `fan_table[]` maps CPU temperature thresholds to fan settings with separate up/down hysteresis.
- `g4fan_driver` is an I2C driver for `MAC,ds1775` and `MAC,adm1030`.
- `therm_of_driver` is a platform driver matching the OF `fan` node compatible with `adm1030`.

## Control Flow
Module init verifies `power-mgt` thermal-info and `PowerMac3,6`, creates a platform device for the fan node, and registers the platform driver. Platform probe adds the I2C driver and scans consecutive Mac I2C adapters for DS1775/ADM1030 devices if OF did not instantiate them. Once both clients attach, `g4fand` starts, saves registers, configures measurement/fan control, creates temperature attributes, and periodically polls CPU/case temperatures. It adjusts fan setting when hysteresis thresholds are crossed. On client removal or module exit, the thread stops and saved registers/sysfs files are restored.

## Dependencies
It depends on I2C, OF/platform devices, PowerMac machine compatibility data, MacIO headers, kthreads, mutexes, and DS1775/ADM1030 register behavior.

## Integration Points
The driver exposes `cpu_temperature` and `case_temperature` sysfs files on the compatibility platform device. It integrates with I2C client discovery and with OF machine/thermal metadata to avoid loading on unsupported designs.

## Risks
Global singleton state prevents multiple independent instances. Hardware support is explicitly tuned from empirical observations for one thermal design. I2C scanning by adapter name and address range can miss or misidentify unusual setups. Temperature/fan control failure can have thermal consequences.

## Test/Build Signals
Build requires I2C and OF platform support. Runtime signals include successful `PowerMac3,6` match, detection logs for ADM1030 and DS1775, creation of temperature attributes, periodic fan adjustment logs, and register restoration on unload.
