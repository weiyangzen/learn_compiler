# Research: sources/linux/drivers/regulator/rt6190-regulator.c

## Purpose
This file implements an I2C regulator driver for the Richtek RT6190 high-voltage buck-boost output. It supports 16-bit voltage and current limit selectors, runtime PM around output enable, optional hardware enable GPIO, active discharge, operating mode, error flags, and optional IRQ fault notification.

## Important APIs/Data Structures
- `struct rt6190_data` stores device, regmap, optional enable GPIO, and cached alert events.
- `rt6190_regulator_desc` describes one voltage regulator from 3 V to 32 V in 20 mV steps with selector minimum 150.
- Custom ops implement raw little-endian voltage/current selector access, current limit calculations, enable/disable sequencing, mode, and error flags.
- `rt6190_irq_handler()` reads and write-clears `RT6190_REG_ALERT1`, caches alert bits, and sends regulator notifier events.
- Runtime PM callbacks power gate the device with the optional enable GPIO and synchronize regcache.

## Control Flow
Probe optionally asserts enable GPIO, initializes regmap with flat cache, validates the Richtek VID, writes initialization registers, enables runtime PM, registers the regulator, and conditionally requests IRQ. Enabling the regulator resumes runtime PM, snapshots output configuration, enables the PWM output, restores configuration that hardware resets on enable, and enables GCP. Disabling disables GCP, disables the regulator, clears cached alerts, and drops runtime PM usage.

## Dependencies
The driver depends on I2C, GPIO, regmap cache, runtime PM, optional IRQ support, OF regulator init data, and regulator core.

## Integration Points
The compatible is `richtek,rt6190`. Consumers use one regulator from the I2C node. Optional `enable` GPIO controls chip accessibility, and an IRQ line enables asynchronous fault reporting.

## Risks
If enable sequence steps fail after `pm_runtime_get_sync()`, the code may return without balancing runtime PM usage. `rt6190_init_registers()` writes `RT6190_REG_RATIO` but does not immediately check its return before the next write, so a failed ratio write can be overwritten by later return handling. Cached alert events are only cleared on disable. Raw selector endianness must match the chip.

## Test/Build Signals
Build with I2C, GPIO, runtime PM, regmap, IRQ, OF regulator, and regulator support. Runtime tests should validate VID check, register initialization, 16-bit voltage/current programming, current limit bounds, enable restore behavior, runtime suspend/resume, IRQ notifier delivery, and cached error flag reporting.
