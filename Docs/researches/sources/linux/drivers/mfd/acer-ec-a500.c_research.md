# Research: sources/linux/drivers/mfd/acer-ec-a500.c

## Purpose
Provides the Acer Iconia Tab A500 embedded-controller MFD parent. It exposes the KB930 EC over I2C/regmap, creates battery and LED child devices, and optionally wires the EC into system power-off and restart paths.

## Important APIs/Data Structures
- `a500_ec_regmap_bus` implements custom SMBus word read/write access for an 8-bit register, 16-bit little-endian value regmap.
- `a500_ec_read()` and `a500_ec_write()` retry failing SMBus transfers up to five times with long sleeps for EC recovery.
- `a500_ec_cells[]` registers `acer-a500-iconia-battery` and `acer-a500-iconia-leds`.
- `a500_ec_poweroff()` and `a500_ec_restart_notify()` send shutdown, warm reboot, or cold reboot commands.
- Global `a500_ec_client_pm_off` is the power-management I2C client used by callbacks that have no device argument.

## Control Flow
Probe initializes the custom regmap, registers the two MFD children, and, when the DT node is a system power controller, stores the I2C client, registers a restart notifier, and installs `pm_power_off` if empty. Removal only unwinds the power-controller hooks. Read/write callbacks perform direct SMBus transactions, log errors, and delay after current reads.

## Dependencies
Depends on I2C SMBus word transactions, regmap custom bus support, MFD core, OF power-controller detection, and Linux reboot/power-off infrastructure.

## Integration Points
The child battery and LED drivers inherit the parent device and use the regmap provided by this MFD parent. The system shutdown/restart framework invokes EC commands when the node is marked as the system power controller.

## Risks
The power-off path uses a global client pointer and blocking delays, so lifetime and single-controller assumptions matter. EC retry sleeps are very long and can stall probe or child accesses. Command register/opcode pairing is firmware-specific; swapping opcode values silently breaks shutdown or reboot.

## Test/Build Signals
Build with the Acer A500 EC MFD option and I2C/regmap enabled. Runtime signals include successful child creation, regmap reads from the battery driver, LED child binding, and real shutdown/restart behavior on a DT node with `system-power-controller`.
