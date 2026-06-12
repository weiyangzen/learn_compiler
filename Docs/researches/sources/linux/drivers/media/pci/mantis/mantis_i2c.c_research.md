# Research: sources/linux/drivers/media/pci/mantis/mantis_i2c.c

## Purpose
`mantis_i2c.c` implements a custom I2C adapter over the Mantis bridge registers so demodulators, tuners, EEPROMs, and board peripherals can be accessed by standard Linux I2C clients.

## Important APIs/Data Structures
Exported APIs are `mantis_i2c_init` and `mantis_i2c_exit`. Internal operations include `mantis_i2c_read`, `mantis_i2c_write`, `mantis_i2c_xfer`, and `mantis_i2c_func`. `mantis_algo` advertises `I2C_FUNC_SMBUS_EMUL` and routes transfers through hardware register programming.

## Control Flow
Init prepares wait queues and `i2c_lock`, fills the adapter, registers it with `i2c_add_adapter`, clears pending I2C interrupt state, and masks `MANTIS_INT_I2CDONE`. Transfer serializes with `i2c_lock`; byte-mode combined write/read requests may be collapsed into one hardware transaction, otherwise reads and writes are performed byte-by-byte with polling for `I2CDONE` and `I2CRACK`. Exit masks I2C interrupts and removes the adapter.

## Dependencies
It depends on Linux I2C adapter APIs, Mantis MMIO/register definitions, and `mantis_hwconfig.i2c_mode`.

## Integration Points
Board frontend attach functions use the registered adapter for demod/tuner clients. `mantis_ioc.c` uses it to read EEPROM MAC data.

## Risks
Polling loops use fixed `TRIALS` rather than sleepable waits and can fail silently if ACK bits do not behave as expected. Incorrect board I2C mode can break frontend attachment.

## Test/Build Signals
Runtime signals include successful EEPROM reads and frontend/tuner I2C probes. Build verifies `i2c_algorithm` integration and Mantis register symbols.
