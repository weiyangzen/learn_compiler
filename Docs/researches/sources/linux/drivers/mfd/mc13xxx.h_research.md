# Research: sources/linux/drivers/mfd/mc13xxx.h

## Purpose
This private header defines the shared internal structures and constants used by the MC13xxx common core and its I2C/SPI transports.

## Important APIs and Data Structures
Constants include `MC13XXX_NUMREGS`, `MC13XXX_IRQ_REG_CNT`, and `MC13XXX_IRQ_PER_REG`. `struct mc13xxx_variant` holds the chip name and revision printer callback. `struct mc13xxx` is the central per-device state: regmap, device pointer, variant, regmap IRQ descriptors/chip data, mutex, parent IRQ, feature flags, and ADC state flags. The header declares the three variant objects and the common lifecycle functions `mc13xxx_common_init()` and `mc13xxx_common_exit()`.

## Control Flow
This header has no runtime control flow. It enables bus drivers to allocate and populate `struct mc13xxx` before passing control to `mc13xxx_common_init()`. The common core then fills the IRQ arrays and uses the same structure for subdevice integration and exported helper APIs.

## Dependencies
It depends on `linux/mutex.h`, `linux/regmap.h`, and the public `linux/mfd/mc13xxx.h` header for externally visible flags, registers, and platform data.

## Integration Points
Included by `mc13xxx-core.c`, `mc13xxx-i2c.c`, and `mc13xxx-spi.c`. It is not a public include path for child drivers; child drivers should use the public MFD header.

## Risks
Because `struct mc13xxx` is shared between transports and common code, changes to it affect all MC13xxx buses. The fixed IRQ array size assumes exactly two 24-bit IRQ banks. Adding variants with different interrupt layout requires changing this internal contract.

## Test and Build Signals
Compile coverage comes from both MC13xxx transport drivers and the common core. A header change should be validated by building I2C and SPI variants together.
