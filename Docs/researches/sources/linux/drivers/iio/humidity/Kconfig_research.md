# Research: sources/linux/drivers/iio/humidity/Kconfig

## Purpose
This Kconfig menu declares build-time options for IIO humidity and temperature sensor drivers, including direct I2C/GPIO devices, HID sensor hub devices, and the split HTS221 core/bus implementation.

## Important APIs/Data Structures
- User-visible configs include `AM2315`, `DHT11`, `ENS210`, `HDC100X`, `HDC2010`, `HDC3020`, `HID_SENSOR_HUMIDITY`, `HTS221`, `HTU21`, `SI7005`, and `SI7020`.
- Hidden transport configs `HTS221_I2C` and `HTS221_SPI` select regmap bus support behind `HTS221`.
- Select clauses enable required framework helpers such as `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `CRC7`, `CRC8`, `HID_SENSOR_IIO_COMMON`, and `IIO_MS_SENSORS_I2C`.

## Control Flow
The menu exposes each driver as tristate where appropriate. Enabling a driver pulls in its required helper libraries; enabling HTS221 automatically selects I2C and/or SPI transport modules based on available bus support.

## Dependencies
Depends on subsystem symbols including `I2C`, `GPIOLIB`, `HID_SENSOR_HUB`, `SPI_MASTER`, IIO buffering, CRC helpers, and common sensor helper libraries.

## Integration Points
Entries feed the humidity `Makefile` object selections. Help text documents module names used by modprobe and packaging. The menu is sourced from the broader IIO Kconfig hierarchy.

## Risks
Hidden HTS221 transport selection can build both transports when both buses are enabled. `DHT11` permits `COMPILE_TEST` with no real GPIO hardware. Incorrect select/dependency relationships can produce link failures in modular builds.

## Test/Build Signals
Useful signals are allmodconfig and targeted builds for each config symbol, including HTS221 as built-in/module and buffer/no-buffer combinations where supported.
