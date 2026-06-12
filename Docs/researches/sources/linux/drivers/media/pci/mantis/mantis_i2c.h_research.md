# Research: sources/linux/drivers/media/pci/mantis/mantis_i2c.h

## Purpose
`mantis_i2c.h` declares Mantis I2C adapter lifecycle helpers and local transfer flags.

## Important APIs/Data Structures
It defines `I2C_STOP` and `I2C_READ` bit flags and declares `mantis_i2c_init` and `mantis_i2c_exit`, both operating on `struct mantis_pci`.

## Control Flow
The header supports probe-time adapter registration after PCI/stream routing and before EEPROM, DMA, and frontend setup. It also supports teardown after DVB/DMA users are gone.

## Dependencies
It depends on the shared Mantis PCI state and the Linux I2C subsystem used in the implementation.

## Integration Points
`mantis_cards.c` uses the lifecycle helpers; board frontend files depend on the adapter registered by this code to attach demodulators and tuners.

## Risks
Only lifecycle functions are declared here, so transfer behavior remains implicit in `mantis_i2c.c`. Callers must not access the adapter after `mantis_i2c_exit`.

## Test/Build Signals
Compile-time signal is linkage with `mantis_i2c.c`; runtime signal is I2C adapter creation and successful downstream device probing.
