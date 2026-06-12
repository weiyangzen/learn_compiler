# Research: sources/linux/drivers/i2c/busses/i2c-sibyte.c

## Purpose
This file implements SMBus adapter support for SiByte boards, exposing two fixed hardware SMBus channels through the Linux I2C SMBus algorithm interface.

## Important APIs/Data Structures
`struct i2c_algo_sibyte_data` stores private data, bus number, and CSR register base. Two static adapter/data pairs represent SMBus 0 and SMBus 1. `i2c_sibyte_algo` supplies `.smbus_xfer` and `.functionality`.

## Control Flow
Module init logs adapter availability, configures SMBus 0 for 100 kHz and SMBus 1 for 400 kHz, and registers both numbered adapters. `smbus_xfer()` busy-waits for the controller to become idle, writes command/data/start registers according to SMBus transaction size, waits for completion, clears error status, and copies one- or two-byte read results back to the caller. Module exit unregisters both adapters.

## Dependencies
The driver depends on SiByte CSR register definitions and accessors from architecture headers, fixed CKSEG1 physical register bases, the Linux I2C core, and module init/exit registration. It does not use platform devices, PCI, OF, IRQs, or runtime PM.

## Integration Points
The adapters are statically numbered 0 and 1 and classed as HWMON. Supported functionality is SMBus quick, byte, byte-data, and word-data. Frequencies are programmed through `R_SMB_FREQ` before adapter registration.

## Risks
Busy waits have no timeout, so a stuck SMBus busy bit can hang the caller. Only two fixed board adapters are supported. The implementation handles no block transfers or raw I2C messages. Error-type mapping is limited to `-EIO` or `-ENXIO`.

## Test/Build Signals
Build registration is through `module_init(i2c_sibyte_init)` and `module_exit(i2c_sibyte_exit)`. Tests should cover both adapters registering, supported SMBus sizes, read result byte ordering, error bit clearing, unsupported transaction rejection, and failure to register the second bus causing cleanup of the first.
