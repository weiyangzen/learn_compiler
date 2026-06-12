# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-i2c.h

## Purpose
This header exposes the MxL111SF I2C adapter transfer function to the parent USB driver.

## Important APIs/Data Structures
The sole API is `mxl111sf_i2c_xfer(struct i2c_adapter *adap, struct i2c_msg msg[], int num)`. It uses standard Linux `struct i2c_adapter` and `struct i2c_msg` types.

## Control Flow
The header has no runtime control flow. The implementation chooses software or hardware I2C based on chip revision and is wired into an `i2c_algorithm` in `mxl111sf.c`.

## Dependencies
It includes `<linux/i2c.h>`. The implementation also depends on MXL USB control and register access, but the header keeps the public surface generic.

## Integration Points
`mxl111sf.c` references this function in `mxl111sf_i2c_algo`. Any attached frontend, tuner, port expander, or EEPROM access goes through the algorithm.

## Risks
Because only `master_xfer` is declared, callers rely on `mxl111sf.c` to advertise the proper functionality flags. Mis-matched prototypes would break the I2C algorithm at build time.

## Test/Build Signals
Build should validate the declaration against `mxl111sf-i2c.c`. Runtime evidence is successful I2C probing of EEPROM, demods, tuners, and port expander devices through the DVB USB adapter.
