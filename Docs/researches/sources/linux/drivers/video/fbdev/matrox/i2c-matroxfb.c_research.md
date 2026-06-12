# Research: sources/linux/drivers/video/fbdev/matrox/i2c-matroxfb.c

## Purpose
This file provides software I2C buses exposed through Matrox DAC GPIO pins. It registers DDC adapters for display probing and, on dual-head hardware, a MAVEN bus used to discover the Matrox TV-output encoder.

## Important APIs and Data Structures
The module registers a `struct matroxfb_driver` named `i2c-matroxfb` with `matroxfb_register_driver()`. Per-device state is `struct matroxfb_dh_maven_info`, containing three `struct i2c_bit_adapter` instances for `maven`, `ddc1`, and `ddc2`. GPIO helpers include `matroxfb_read_gpio()`, `matroxfb_set_gpio()`, `matroxfb_i2c_set()`, and the bit-algorithm callbacks `matroxfb_gpio_setsda()`, `matroxfb_gpio_setscl()`, `matroxfb_gpio_getsda()`, and `matroxfb_gpio_getscl()`.

## Control Flow
Module init registers the Matrox subdriver. When a Matrox framebuffer is available, `i2c_matroxfb_probe()` allocates state, initializes DAC GPIO registers, registers primary DDC using chip-specific GPIO masks, and, for dual-head devices, attempts secondary DDC and MAVEN buses. If the MAVEN bus is registered, it scans address `0x1b` for a `"maven"` I2C client. Removal unregisters any initialized adapters in reverse order and frees the state.

## Dependencies
The file depends on Matrox base structures and subdriver registration, DAC register access helpers, `matroxfb_maven.h` for `struct i2c_bit_adapter`, Linux I2C core, `i2c-algo-bit`, and allocation helpers.

## Integration Points
It plugs into the Matrox extension mechanism rather than PCI probing directly. The created I2C adapters are parented to the PCI device and named with the framebuffer node. MAVEN detection integrates with the separate MAVEN I2C driver, while DDC adapters expose monitor buses to the kernel I2C infrastructure.

## Risks
GPIO access is shared with other software; the code explicitly resets `DAC_XGENIODATA` because XFree may modify it. Secondary DDC failure can be nonfatal, including a special `-ENODEV` VGA-to-TV plug case. Probe failure after primary DDC allocation must unwind correctly. The bit-banged bus depends on correct open-drain semantics implemented by inverting requested state into GPIO direction/control bits.

## Test and Build Signals
Build coverage requires `CONFIG_FB_MATROX_I2C`, I2C core, and bit-bang algorithm support. Runtime signals include adapter registration names such as `DDC:fbN #0`, optional `DDC:fbN #1`, and `MAVEN:fbN`, successful scan of a MAVEN client when present, and clean adapter removal when the Matrox framebuffer or module is unloaded.
