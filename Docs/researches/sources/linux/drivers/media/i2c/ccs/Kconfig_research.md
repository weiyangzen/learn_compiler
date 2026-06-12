# Research: sources/linux/drivers/media/i2c/ccs/Kconfig

## Purpose
This Kconfig fragment declares the build option for the generic MIPI CCS/SMIA++/SMIA camera sensor driver.

## Important APIs/data structures
- `config VIDEO_CCS` defines a tristate option labeled `MIPI CCS/SMIA++/SMIA sensor support`.
- `depends on HAVE_CLK` requires clock framework availability.
- `select V4L2_CCI_I2C` ensures the driver has the V4L2 CCI-over-I2C register access helper.
- `select VIDEO_CCS_PLL` ensures the generic CCS PLL calculator is built when the sensor driver is enabled.

## Control flow
There is no runtime control flow. During kernel configuration, enabling `VIDEO_CCS` as built-in or module pulls in the required helper symbols and makes the corresponding Makefile build `ccs.o`.

## Dependencies
The fragment depends on the surrounding media I2C Kconfig hierarchy and on symbols defined elsewhere: `HAVE_CLK`, `V4L2_CCI_I2C`, and `VIDEO_CCS_PLL`.

## Integration points
This file integrates the CCS driver directory with kernel configuration. Its `VIDEO_CCS` symbol is consumed by `sources/linux/drivers/media/i2c/ccs/Makefile` to decide whether to build the composite `ccs.o` object.

## Risks
Because helper options are selected automatically, missing or incorrectly defined `V4L2_CCI_I2C` or `VIDEO_CCS_PLL` symbols will surface as configuration/build failures. The option only depends on `HAVE_CLK`; other runtime requirements such as I2C, firmware endpoints, and sensor-specific data must be handled elsewhere in the larger Kconfig context.

## Test/build signals
Configuration signals include `VIDEO_CCS=m` or `VIDEO_CCS=y` being selectable when `HAVE_CLK` is true. Build signals include the CCS object list compiling and linking with CCI and PLL helper support.
