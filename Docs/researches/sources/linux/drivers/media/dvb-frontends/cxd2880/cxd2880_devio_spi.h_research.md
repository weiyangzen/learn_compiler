# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.h

## Purpose
Declares the SPI-backed register I/O constructor for the CXD2880 internal I/O abstraction.

## Important APIs/Data Structures
`cxd2880_io_spi_create(struct cxd2880_io *io, struct cxd2880_spi *spi, u8 slave_select)` initializes the `cxd2880_io` callback table and stores the SPI object. The header includes common, I/O, SPI, and tuner-demod definitions.

## Control Flow
No executable flow is defined. Callers create or receive a `cxd2880_spi`, then call this constructor before passing the resulting `cxd2880_io` into tuner-demod creation and initialization.

## Dependencies
Depends on `cxd2880_common.h`, `cxd2880_io.h`, `cxd2880_spi.h`, and `cxd2880_tnrdmd.h`.

## Integration Points
The declaration connects SPI bus setup (`cxd2880_spi_device_create_spi()`) to register-level demodulator operations (`cxd2880_tnrdmd_*`).

## Risks
The `slave_select` value is stored but not heavily interpreted in this header; mismatches must be handled by the implementation and hardware protocol assumptions. Passing uninitialized `io` or `spi` will fail at runtime.

## Test/Build Signals
Compile checks verify the constructor is visible to the attach path. Runtime signal is successful register access through the `cxd2880_io` callbacks after SPI setup.
