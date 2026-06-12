# Research: sources/linux/drivers/staging/iio/frequency/Kconfig

## Purpose
This file defines staging IIO Direct Digital Synthesis driver options.

## Important APIs/Data Structures
`config AD9832` enables Analog Devices AD9832/AD9835 support and depends on SPI. `config AD9834` enables AD9833/AD9834/AD9837/AD9838 support and also depends on SPI.

## Control Flow
Selecting either symbol causes the local Makefile to build the matching SPI DDS driver object. Both drivers expose direct control through sysfs rather than buffered IIO sampling.

## Dependencies
Both options directly depend on SPI and inherit IIO visibility from the parent staging IIO menu.

## Integration Points
The file integrates DDS output drivers into the staging IIO frequency category.

## Risks
No shared Kconfig symbol exists for DDS attribute helpers; the source files include `dds.h` directly. Any bus support beyond SPI would need new symbols and objects.

## Test/Build Signals
Signals include the AD9832 and AD9834 options appearing under Direct Digital Synthesis and the corresponding objects being built when enabled.
