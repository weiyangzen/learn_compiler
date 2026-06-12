# Research: sources/linux/drivers/media/usb/gspca/m5602/m5602_sensor.h

## Purpose
Defines the common sensor contract used by the ALi m5602 GSPCA bridge driver. The header is the narrow interface between `m5602_core.c` and each concrete sensor implementation.

## Important APIs/Data Structures
`enum sensors` assigns force-detection IDs for OV9650, S5K83A, S5K4AA, MT9M111, PO1030, and OV7660. `enum instruction` classifies initialization script entries as `BRIDGE`, `SENSOR`, or `SENSOR_LONG`. `struct m5602_sensor` carries the sensor name, I2C slave address, register width, and lifecycle callbacks: `probe`, `init`, `init_controls`, `start`, `stop`, and `disconnect`. The file also defines private V4L2 control IDs for green balance and noise suppression.

## Control Flow
The header has no executable flow. Runtime flow is data-driven: `m5602_core.c` stores a pointer to one static `struct m5602_sensor` instance and calls its callbacks during probe, initialization, streaming start/stop, and disconnect.

## Dependencies
It includes `m5602_bridge.h`, which supplies the shared `struct sd` and bridge register context used by all callback signatures. It depends on V4L2 control ID macros through that include chain.

## Integration Points
Every listed m5602 sensor header instantiates a static `struct m5602_sensor` with the callback table declared here. `m5602_core.c` relies on `i2c_slave_id` and `i2c_regW` when forming sensor I2C transactions through the bridge.

## Risks
The callback table is not versioned or capability-flagged, so behavior is inferred from null checks and sensor-specific choices. The `i2c_regW` limit is enforced by the core, so an incorrect width in a sensor descriptor can make reads/writes fail or silently truncate intended register accesses.

## Test/Build Signals
Build coverage comes from compiling all m5602 sensor objects against this header. Runtime signals are successful sensor detection, V4L2 control registration, and clean stream start/stop callbacks through the `m5602_sensor` table.
