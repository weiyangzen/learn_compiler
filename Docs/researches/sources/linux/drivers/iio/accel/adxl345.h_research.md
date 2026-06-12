# Research: sources/linux/drivers/iio/accel/adxl345.h

## Purpose
`adxl345.h` is the shared header for the ADXL345/ADXL375 IIO core and its I2C/SPI frontends. It defines the register map, bit fields, device ID, FIFO constants, scale constants, chip metadata, volatile-register helper declaration, and core probe entry point.

## Important APIs/Data Structures
- Register macros cover threshold, offset, tap, activity/inactivity, free-fall, bandwidth, power, interrupt, data, and FIFO registers.
- Bit masks define interrupt sources, bandwidth/rate fields, power-control fields, data-format fields, and FIFO fields.
- `ADXL345_DEVID`, `ADXL345_USCALE`, and `ADXL375_USCALE` provide identity and per-chip acceleration scale constants.
- `struct adxl345_chip_info` stores the exposed device name and micro-scale value.
- `adxl345_is_volatile_reg()` is declared for bus regmap configs.
- `adxl345_core_probe()` is declared for I2C/SPI frontends.

## Control Flow
Bus frontends include this header to configure regmap, construct per-chip `adxl345_chip_info`, and call `adxl345_core_probe()`. The core includes it to implement volatile register detection, use register constants across raw/event/FIFO paths, and consume the chip info selected by firmware or bus IDs.

## Dependencies
- Regmap forward declaration for transport-neutral probe signatures.
- Linux bit macros and IIO-facing types through source users.
- Shared implementation in `adxl345_core.c`.

## Integration Points
- Used by `adxl345_core.c`, `adxl345_i2c.c`, and `adxl345_spi.c`.
- Defines the ABI between transport modules and namespace `IIO_ADXL345`.
- Represents both ADXL345 and ADXL375 in the same core through scale metadata.

## Risks
- ADXL345 and ADXL375 share much of the register interface but use different scales; wrong chip info produces incorrect userspace units.
- Register and bit definitions drive many event and FIFO paths; mistakes can affect interrupts, measurement mode, or buffer data.
- The core probe signature includes a bus-specific setup callback and FIFO delay flag that frontends must pass correctly.

## Test/Build Signals
- Both bus frontends should compile against the same declarations.
- Enabling either ADXL345 frontend should link against `adxl345_core`.
- Matching ADXL345 versus ADXL375 should produce different scale values through the core.
