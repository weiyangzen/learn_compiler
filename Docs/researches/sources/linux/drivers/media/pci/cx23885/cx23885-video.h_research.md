# Research: sources/linux/drivers/media/pci/cx23885/cx23885-video.h

## Purpose

This header exposes Flatiron audio ADC I2C access helpers from the analog video implementation.

## Important APIs/Data Structures

- `cx23885_flatiron_write(struct cx23885_dev *dev, u8 reg, u8 data)` writes an 8-bit Flatiron register.
- `cx23885_flatiron_read(struct cx23885_dev *dev, u8 reg)` reads an 8-bit Flatiron register.

## Control Flow

- The header has no runtime flow. The helpers are used by video/audio mux code to select baseband audio paths.

## Dependencies

- Requires `struct cx23885_dev` and fixed-width integer types to be available from including context.
- Implemented in `cx23885-video.c`, which uses the internal I2C adapter from `cx23885-i2c.c`.

## Integration Points

- Included by `cx23885-video.c`; other local code can use it for Flatiron register access without exposing broader video internals.

## Risks

- The header only declares low-level read/write helpers; callers must know Flatiron register meanings and valid values.
- There is no locking contract in the header, so concurrent audio mux operations should rely on higher-level device serialization.

## Test/Build Signals

- Build signal: helper prototypes should match the implementation and any callers should compile without implicit declarations.
