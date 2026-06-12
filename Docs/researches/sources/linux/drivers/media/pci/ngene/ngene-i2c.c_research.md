# Research: sources/linux/drivers/media/pci/ngene/ngene-i2c.c

## Purpose
This file implements nGene I2C adapters by routing Linux I2C transfers through firmware commands. It supports the message forms needed by demod, tuner, EEPROM, XO2, and CI probes used by the card profile layer.

## Important APIs/Data Structures
- `ngene_i2c_init()` registers an `i2c_adapter` for a channel.
- `ngene_i2c_master_xfer()` is the adapter transfer implementation.
- `ngene_command_i2c_read()` and `ngene_command_i2c_write()` build `CMD_I2C_READ` and `CMD_I2C_WRITE` firmware commands.
- `ngene_i2c_set_bus()` switches external I2C buses through GPIO commands when the card profile enables that access mode.

## Control Flow
Each adapter stores its owning `struct ngene_channel` as adapter data. Transfers lock `dev->i2c_switch_mutex`, select the channel bus if needed, and support three patterns: write-then-read, pure write, and pure read. Each pattern is converted into a firmware command and dispatched via `ngene_command()`. Success returns the original number of I2C messages; unsupported or failed patterns return `-EIO`.

## Dependencies
The file depends on Linux I2C core APIs and the nGene firmware command interface declared in `ngene.h` and implemented by `ngene-core.c`. Optional bus switching depends on `ngene_command_gpio_set()` and `card_info->i2c_access`.

## Integration Points
`ngene-core.c` initializes adapters 0 and 1 after firmware load. `ngene-cards.c` uses those adapters for frontend/tuner probing, EEPROM access, XO2 detection, and CXD2099 probing.

## Risks
Only simple I2C transfer forms are supported; combined transactions outside write-then-read fail. Firmware responses are minimally validated by address/status byte checks. GPIO bus switching is serialized but assumes the card profile's channel numbering matches hardware wiring.

## Test/Build Signals
Build requires the core command symbols. Runtime success is visible indirectly through successful demod/tuner I2C probing. Transfer failures usually surface as missing frontend, tuner, EEPROM, or CI devices during probe.
