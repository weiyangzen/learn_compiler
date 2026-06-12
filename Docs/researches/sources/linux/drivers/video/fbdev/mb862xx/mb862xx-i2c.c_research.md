# Research: sources/linux/drivers/video/fbdev/mb862xx/mb862xx-i2c.c

## Purpose
This file implements the hardware I2C adapter for MB862xx Coral-P(A) and Lime display controllers.

## Important APIs/Data Structures
It provides `mb862xx_i2c_init()` and `mb862xx_i2c_exit()` for the framebuffer driver. A static `i2c_adapter` uses `mb862xx_algo`, whose `master_xfer` is `mb862xx_xfer()` and whose functionality advertises `I2C_FUNC_SMBUS_BYTE_DATA`.

## Control Flow
Transfers iterate over I2C messages, send an address with start or repeated-start handling, perform byte reads/writes through controller registers, and issue stop at the end. Event waiting polls the bus control register until interrupt or bus error bits appear.

## Dependencies
It depends on `mb862xxfb_par` register base pointers, `inreg()`/`outreg()` macros, and I2C register/bit definitions from `mb862xx_reg.h`. Timing uses `udelay()`.

## Integration Points
`coralp_init()` calls `mb862xx_i2c_init()` for PCI Coral devices. The registered adapter lets other kernel I2C clients use the GDC I2C bus.

## Risks
The adapter object is static, so multiple MB862xx devices would share adapter storage. The wait loop has no explicit timeout and depends on hardware eventually setting interrupt or error bits.

## Test/Build Signals
Build requires `CONFIG_FB_MB862XX_I2C`. Runtime signals include successful `i2c_add_adapter()`, byte transfer completion, and clean `i2c_del_adapter()` during remove.
