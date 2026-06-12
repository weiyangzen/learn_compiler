# Research: sources/linux/drivers/gpio/gpio-pca9570.c

## Purpose
This driver supports PCA9570/PCA9571 and SLG7XL45106 I2C GPO expanders. The devices are output-only, so the gpiochip exposes set/get and reports every line as output.

## Important APIs/Data Structures
`struct pca9570_chip_data` supplies GPIO count and optional command byte. `struct pca9570` stores the gpiochip, match data, mutex, and cached output byte. SMBus byte or byte-data access is selected by the command field.

## Control Flow
Probe allocates state, fills gpiochip callbacks, obtains match data, initializes the mutex, reads the current output level into `out`, stores client data, and registers the gpiochip. `pca9570_set()` modifies the cached output byte under lock, writes it to the device, and updates the cache only on success.

## Dependencies
The driver depends on I2C/SMBus support, device match data from I2C or OF tables, and GPIO core support.

## Integration Points
It matches `pca9570`, `pca9571`, and `slg7xl45106`. The Dialog SLG7XL45106 uses command register `0xDB`, while PCA parts use raw byte transfers.

## Risks
Probe ignores failure from the initial output read, so the cache can remain zero if the read fails and later writes may overwrite unknown hardware state. The device is output-only; consumers expecting direction changes to input are not supported. All operations can sleep via I2C, and `can_sleep` is set accordingly.

## Test/Build Signals
Build requires I2C and GPIO support. Runtime checks should verify match data is present, output cache initialization, raw-byte versus command-byte transfers, and correct line counts for 4- and 8-output devices.
