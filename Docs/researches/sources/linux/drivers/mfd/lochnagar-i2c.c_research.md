# Research: sources/linux/drivers/mfd/lochnagar-i2c.c

## Purpose
This I2C driver is the core bus interface for Cirrus Logic Lochnagar 1 and 2 evaluation boards. It resets and identifies the board, creates the appropriate regmap, applies register patches, exports analogue configuration synchronization, and populates child devices from device tree.

## Important APIs/Data Structures
`struct lochnagar_config` selects expected device ID, name, type, regmap config, and patch table. Separate regmap configs define Lochnagar 1 8-bit registers and Lochnagar 2 16-bit registers. `lochnagar_update_config()` is exported for children needing Lochnagar 2 analogue path synchronization.

## Control Flow
Probe obtains reset and optional present GPIOs, holds reset briefly, releases reset, initializes the matching regmap, waits for boot by polling the software-reset register for device ID, validates ID, reads firmware IDs, registers the patch sequence, and calls `devm_of_platform_populate()` to create child nodes.

## Dependencies
It depends on I2C, OF matching/population, GPIO descriptors, regmap with cache support, MFD headers for Lochnagar register definitions, mutexes, and lockdep assertions.

## Integration Points
It matches `cirrus,lochnagar1` and `cirrus,lochnagar2`. Children are device-tree nodes rather than static MFD cells, and they share `struct lochnagar` plus the regmap.

## Risks
Boot identification waits up to ten 350 ms retries and fails if reset or I2C timing is wrong. `lochnagar_update_config()` requires callers to hold `analogue_config_lock`.

## Test/Build Signals
Runtime signals include a "Found lochnagar" log with revision and firmware, successful patch registration, and child OF platform devices populated.
