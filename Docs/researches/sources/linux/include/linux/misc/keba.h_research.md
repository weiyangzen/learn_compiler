# Research: sources/linux/include/linux/misc/keba.h

## Purpose
This header defines KEBA auxiliary-device wrapper structures for board-specific I2C, SPI, fan, battery, and UART controller functions.

## Important APIs/Data Structures
`struct keba_i2c_auxdev`, `struct keba_spi_auxdev`, `struct keba_fan_auxdev`, `struct keba_batt_auxdev`, and `struct keba_uart_auxdev` each embed `struct auxiliary_device` plus an I/O `resource`. I2C and SPI variants carry board-info arrays and counts; UART also carries an IRQ.

## Control Flow
There are no functions. A parent KEBA driver is expected to allocate/populate these wrapper structs, register the embedded auxiliary device, and let function drivers retrieve the surrounding container during probe.

## Dependencies
It includes `linux/auxiliary_bus.h` and forward-declares I2C and SPI board info types. The `resource` type is expected through normal auxiliary/device include chains.

## Integration Points
The file integrates KEBA multi-function hardware with Linux auxiliary bus probing and with I2C/SPI board-info based child-device creation. It also provides common payloads for fan, battery, and UART subdrivers.

## Risks
The embedded auxiliary-device pattern requires object lifetime to outlive auxiliary driver probes/removes. `info_size` must match the board-info array length. UART IRQ and I/O resources must be valid before child registration.

## Test/Build Signals
Build coverage comes from KEBA parent and auxiliary drivers. Runtime signals include successful auxiliary-device registration, child probe with correct resource ranges, I2C/SPI device instantiation, and UART interrupt acquisition.
