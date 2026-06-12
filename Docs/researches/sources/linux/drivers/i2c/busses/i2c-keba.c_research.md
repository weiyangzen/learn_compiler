# Research: sources/linux/drivers/i2c/busses/i2c-keba.c

## Purpose

This auxiliary-bus driver supports a KEBA FPGA I2C controller IP core. It registers an I2C adapter and can also instantiate known board devices supplied by the KEBA auxiliary device metadata.

## Important APIs/Data Structures

`struct ki2c` holds the KEBA auxiliary device, mapped controller base, adapter, and an array of registered `i2c_client` pointers. The controller exposes capability, control, direct-control, status, and data registers.

The algorithm provides `.xfer = ki2c_xfer` and functionality advertises I2C plus SMBus emulation. Auxiliary matching uses `"keba.i2c"`.

## Control Flow

Probe allocates state, maps the auxiliary I/O resource, fills the adapter, enables the controller, resets the bus, registers the adapter with `devm_i2c_add_adapter()`, and scans/registers known `i2c_board_info` devices from `keba_i2c_auxdev`.

Every transfer first takes the hardware `IN_USE` semaphore by polling the status register. It then sends a START and address for the first message or a repeated start for later messages. Repeated-start writes are explicitly rejected; repeated starts are only supported for reads. Write messages push bytes through the data register and wait for data completion plus ACK. Read messages perform the controller's dummy-read sequence, manage TXAK before the last byte, and switch to transmit mode for the last read to avoid triggering another read. A STOP is sent and the semaphore is released after the loop.

Bus reset uses direct SCL/SDA bit control when the capability bit is present; otherwise it falls back to a bytewise start/data/stop reset sequence.

## Dependencies

The driver depends on the auxiliary bus, KEBA misc definitions, MMIO byte access, polling helpers, I2C core APIs, and board-info scanning APIs.

## Integration Points

It is instantiated by a KEBA parent device that provides a `struct keba_i2c_auxdev`, I/O resource, and optional `i2c_board_info` table. The hardware semaphore supports coexistence with non-Linux processors sharing the same controller.

## Risks

The hardware semaphore can block for up to ten seconds; timeout prevents transfers. Bytewise bus reset is documented as unsafe for interrupted EEPROM writes and can write an extra `0xff`; bitwise reset is preferred when direct-control capability exists. Repeated-start write sequences are unsupported and return `-EINVAL`. Client registration partially rolls back on scan errors other than absent devices.

## Test/Build Signals

Build signals are successful compilation with `linux/misc/keba.h` and auxiliary-bus support. Runtime signals include adapter registration as `"KEBA I2C adapter"`, successful reset at probe, known client instantiation, and no semaphore timeout, stuck SCL/SDA, ACK, or repeated-start-write errors during bus use.
