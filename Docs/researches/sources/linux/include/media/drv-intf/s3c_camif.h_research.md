# Research: sources/linux/include/media/drv-intf/s3c_camif.h

## Purpose
This header defines platform data for Samsung S3C24xx/S3C64xx CAMIF camera-interface drivers, including sensor board info, bus properties, clocking, and optional GPIO resource callbacks.

## Important APIs/Data Structures
- `struct s3c_camif_sensor_info` contains I2C sensor board info, sensor clock frequency, media bus type, I2C bus number, polarity flags, and whether the FIELD signal is used.
- `struct s3c_camif_plat_data` contains the sensor descriptor and optional `gpio_get`/`gpio_put` callbacks.

## Control Flow
Platform code supplies sensor and GPIO data before CAMIF probe. The driver uses it to configure sensor clocking, create/control the I2C subdevice, set bus polarity, and acquire or release GPIO resources through callbacks.

## Dependencies
The header includes `<linux/i2c.h>` and `<media/v4l2-mediabus.h>` for sensor board and bus-type definitions.

## Integration Points
It integrates legacy Samsung platform descriptions with CAMIF V4L2 capture drivers and sensor subdevices. The GPIO callbacks allow board-specific pin setup without hard-coding it in the driver.

## Risks
Wrong clock frequency or bus flags can prevent sensor streaming or corrupt frames. GPIO callbacks must be balanced and safe on probe failure. The `use_field` flag only applies to s3c64xx-style hardware, so misuse can configure unsupported signaling.

## Test/Build Signals
Tests should verify probe with the platform data, sensor I2C registration, GPIO acquisition/release paths, clock setup, and capture with expected polarity and FIELD usage.
