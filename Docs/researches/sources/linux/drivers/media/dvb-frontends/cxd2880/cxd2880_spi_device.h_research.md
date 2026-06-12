# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_spi_device.h

## Purpose
Declares the Linux `spi_device` backend for the CXD2880 internal SPI abstraction.

## Important APIs/Data Structures
`struct cxd2880_spi_device` wraps a Linux `struct spi_device *`. `cxd2880_spi_device_initialize()` configures bus mode and speed. `cxd2880_spi_device_create_spi()` creates a `struct cxd2880_spi` callback facade for that device.

## Control Flow
The expected sequence is to fill `spi_device->spi`, initialize it with mode and speed, create the generic SPI facade, then pass that facade to the SPI register-I/O constructor.

## Dependencies
Includes `cxd2880_spi.h`; the actual `struct spi_device` definition is supplied by implementation or including code through Linux SPI headers.

## Integration Points
This header connects Linux SPI probe state to the bus-neutral CXD2880 register and tuner-demod layers.

## Risks
The wrapper is minimal and does not own the lifetime of the underlying `spi_device`. Invalid lifetime or missing setup can break all subsequent register access.

## Test/Build Signals
Compile validates API availability for the attach path. Runtime signal is successful mode/speed setup followed by register transactions through the generated `cxd2880_spi`.
