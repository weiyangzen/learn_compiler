# Research: sources/linux/include/linux/i2c-dev.h

## Purpose
This header connects the kernel-side I2C character device driver to its UAPI definitions and declares the assigned major number for `/dev/i2c-*` devices.

## Important APIs/Data Structures
It includes `uapi/linux/i2c-dev.h` for ioctl definitions and defines `I2C_MAJOR` as 89.

## Control Flow
There is no executable control flow in this header. The i2c-dev driver uses the major number during character device registration, while userspace-facing ioctl contracts come from the UAPI header.

## Dependencies
The only dependency is the I2C dev UAPI header.

## Integration Points
It integrates with the i2c-dev character device implementation and userspace tools that access adapters through `/dev/i2c-N`.

## Risks
Changing the major number would break the stable device-number ABI. Kernel code should keep ioctl contracts in UAPI rather than duplicating them here.

## Test/Build Signals
Build the i2c-dev driver and verify `/dev/i2c-*` nodes use major 89. Runtime tests should cover common ioctl access through userspace I2C tools.
