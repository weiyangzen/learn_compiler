# Research: sources/linux/drivers/mfd/mc13xxx-core.c

## Purpose
This file is the common MFD core for Freescale/NXP MC13xxx PMIC variants. It provides exported register, lock, IRQ, ADC conversion, revision reporting, and subdevice-registration services shared by I2C and SPI transport drivers.

## Important APIs and Data Structures
Exported APIs include `mc13xxx_lock()`, `mc13xxx_unlock()`, `mc13xxx_reg_read()`, `mc13xxx_reg_write()`, `mc13xxx_reg_rmw()`, `mc13xxx_irq_mask()`, `mc13xxx_irq_unmask()`, `mc13xxx_irq_status()`, `mc13xxx_irq_request()`, `mc13xxx_irq_free()`, `mc13xxx_get_flags()`, `mc13xxx_adc_do_conversion()`, `mc13xxx_common_init()`, and `mc13xxx_common_exit()`. Variant descriptors `mc13xxx_variant_mc13783`, `mc13xxx_variant_mc13892`, and `mc13xxx_variant_mc34708` select revision printing. `struct mc13xxx_adcdone_data` coordinates ADC completion.

## Control Flow
`mc13xxx_common_init()` reads and prints the revision, enables watchdog-immediate reset, initializes regmap IRQ descriptors for two 24-bit interrupt banks, registers a regmap IRQ chip, initializes the mutex, derives feature flags from OF or platform data, and adds child devices for regulators, LEDs, power button, optional codec, touchscreen, ADC, and RTC. ADC conversion locks the chip, rejects concurrent conversions, programs ADC registers, requests the ADCDONE IRQ, waits up to one second, reads four samples, restores touch-screen mode when needed, and clears the busy flag. `mc13xxx_common_exit()` removes children and deletes the regmap IRQ chip.

## Dependencies
The file depends on regmap, regmap-irq, MFD core, OF properties, and definitions from the private `mc13xxx.h` plus public `linux/mfd/mc13xxx.h`.

## Integration Points
`mc13xxx-i2c.c` and `mc13xxx-spi.c` allocate `struct mc13xxx`, initialize `regmap`, set `variant` and `irq`, then call `mc13xxx_common_init()`. Subdevice names are generated from the chip name, such as `mc13892-regulator` or `mc13783-adc`.

## Risks
Several `mc13xxx_add_subdevice*()` return values are ignored, so partial child creation may not fail probe. `mc13xxx_irq_mask()` and `mc13xxx_irq_unmask()` disable/enable Linux virqs rather than writing PMIC masks directly, which relies on regmap-irq behavior. `mc13xxx_adc_do_conversion()` has complex lock dropping and reacquiring around IRQ wait, and error paths must preserve `adcflags`. Platform-data pointer sizes assume non-null nested pointers when flags request optional functions.

## Test and Build Signals
Build with MC13xxx I2C or SPI transport enabled plus regmap-irq. Runtime validation includes revision logging, child creation according to OF flags, interrupt request/free through child drivers, and ADC conversion completion or timeout handling.
