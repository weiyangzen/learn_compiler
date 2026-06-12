# Research: sources/linux/drivers/i2c/busses/i2c-kempld.c

## Purpose

This platform driver provides an I2C bus adapter for Kontron COM modules using the KEM PLD multi-function device. It is modeled after simple OpenCores-style I2C controller sequencing and uses polling under the parent PLD mutex.

## Important APIs/Data Structures

`struct kempld_i2c_data` stores the device, parent `kempld_device_data`, adapter, current message pointer, byte position, message count, state machine state, and whether the PLD I2C logic was already active before probe.

The state enum covers DONE, INIT, ADDR, ADDR10, START, WRITE, READ, and ERROR. Module parameters configure bus frequency, fixed bus number, and GPIO/I2C mux selection. The algorithm uses `.xfer = kempld_i2c_xfer` and supports I2C, 10-bit addresses, and SMBus emulation.

## Control Flow

Probe gets parent PLD data, copies a template adapter, sets ACPI companion linkage, records pre-existing enable state, initializes controller registers under the PLD mutex, and registers a numbered adapter. Initialization disables the controller, computes prescaler values from PLD clock and requested bus frequency, programs GPIO muxing, enables the controller, and sends STOP if the bus is busy.

Transfers initialize message state and repeatedly call `kempld_i2c_process()` under the parent mutex until the state becomes DONE or ERROR, resetting the timeout whenever forward progress occurs. The process function waits for transfer-in-progress to clear, handles arbitration loss/NACK, emits address bytes including 10-bit second address, writes data, reads data, advances across messages, handles `I2C_M_NOSTART`, and sends STOP at the end.

## Dependencies

The driver depends on the KEM PLD MFD API for register access and locking, platform devices, ACPI companion helpers, delay/timing functions, and the I2C core.

## Integration Points

It binds to platform device name `"kempld-i2c"` and receives the parent `kempld_device_data` via `dev_get_drvdata(pdev->dev.parent)`. It shares the PLD register space with other KEMPLD functions through `kempld_get_mutex()` and `kempld_release_mutex()`.

## Risks

The transfer loop is polling-based and times out after one second without progress. Prescaler math differs for PLD spec major version 1 versus later versions, so parent metadata must be correct. On remove, the driver disables I2C only if it was not active before probe, preserving firmware/other-user state. Suspend always disables the I2C logic and resume reinitializes it, which may affect shared users if ordering is wrong.

## Test/Build Signals

Build signals are successful compilation with KEMPLD MFD headers. Runtime signals include `"I2C bus initialized at ...kHz"`, successful numbered adapter addition, transfer completion without `-ETIMEDOUT`, `-EAGAIN`, `-ENXIO`, or `-EIO`, and successful suspend/resume reinitialization.
