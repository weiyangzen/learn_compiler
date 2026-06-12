# Research: sources/linux/drivers/iio/proximity/vl53l1x-i2c.c

## Purpose
`vl53l1x-i2c.c` is an I2C/regmap IIO driver for the ST VL53L1X time-of-flight ranging sensor. It loads the required default configuration blob, initializes ranging, and exposes distance through direct reads and optional IRQ-backed buffered capture.

## Important APIs/Data Structures
`struct vl53l1x_data` contains regmap, completion, optional XSHUT reset control, current distance mode, GPIO polarity, and IRQ number. Helpers read/write 16-bit and 32-bit big-endian register values. `vl53l1x_channels` defines one `IIO_DISTANCE` channel and timestamp; `vl53l1x_info` supplies raw reads and trigger validation.

## Control Flow
Probe allocates the IIO device, initializes 16-bit-address regmap with volatile/readable tables, enables VDD, deasserts optional reset, waits for boot, runs `vl53l1x_chip_init()`, selects long-distance mode, configures a 50 ms timing budget and inter-measurement period, starts continuous autonomous ranging, and registers cleanup. Direct reads claim direct mode, wait for a ready interrupt or poll GPIO status, validate range status, read the final crosstalk-corrected range, and clear IRQ. If IRQ exists, probe registers a device trigger and triggered buffer; IRQ either polls the trigger or completes direct reads.

## Dependencies
The file depends on I2C regmap, regulators, reset controls, completions, IIO triggers/buffers, bitfield helpers, and the ST Ultra Lite Driver-derived register values embedded in the file.

## Integration Points
OF and I2C IDs bind `st,vl53l1x` / `vl53l1x`. The driver leaves ranging active for the device lifetime, so both direct and buffer paths consume the same autonomous stream. Scale exposes millimeters as `0.001`.

## Risks
The model-ID mismatch is informational rather than fatal. Configuration constants are fixed to long mode, 50 ms budget, and 50 ms inter-measurement; userspace cannot tune them here. Invalid range status returns `-EIO`, which can be frequent if hardware reports nonvalid samples.

## Test/Build Signals
Build requires IIO triggered buffer, regmap, regulator, and reset support. Runtime signals include boot-status polling, default blob write, initial VHV calibration, valid range-status reads, raw distance reads, IRQ and polling readiness paths, triggered buffer samples, and cleanup stopping ranging.
