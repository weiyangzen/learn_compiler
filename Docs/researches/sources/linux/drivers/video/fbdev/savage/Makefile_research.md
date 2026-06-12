# Research: sources/linux/drivers/video/fbdev/savage/Makefile

## Purpose
This Makefile describes how the S3 Savage fbdev driver is built. It creates the `savagefb.o` composite object when `CONFIG_FB_SAVAGE` is enabled and conditionally includes I2C/DDC and acceleration source files based on Kconfig options.

## Important APIs and Data Structures
- `obj-$(CONFIG_FB_SAVAGE) += savagefb.o` makes the composite driver participate in the kernel build.
- `savagefb-y += savagefb_driver.o` makes the main PCI/fbdev implementation mandatory for the composite object.
- `savagefb-$(CONFIG_FB_SAVAGE_I2C) += savagefb-i2c.o` conditionally adds DDC support.
- `savagefb-$(CONFIG_FB_SAVAGE_ACCEL) += savagefb_accel.o` conditionally adds hardware acceleration callbacks.

## Control Flow
- Kbuild expands the `obj-*` and `savagefb-*` variables during kernel compilation.
- With only `CONFIG_FB_SAVAGE`, the driver consists of `savagefb_driver.o`.
- Enabling I2C or acceleration appends the corresponding objects to the linked `savagefb.o` module/built-in.

## Dependencies
- Depends on Kbuild composite-object semantics and Kconfig symbols defined outside this file.
- The optional object choices align with conditional declarations and `#if defined(CONFIG_FB_SAVAGE_I2C)` / `CONFIG_FB_SAVAGE_ACCEL` blocks in the C sources.

## Integration Points
- Integrates the files in `drivers/video/fbdev/savage/` into the broader fbdev build.
- Controls whether external functions declared in `savagefb.h` are provided by compiled objects or bypassed by conditional code.

## Risks
- If Kconfig enables call sites without the matching optional object, unresolved symbols would occur; the current Makefile mirrors the source conditionals.
- The main driver must continue to compile when optional objects are absent, relying on fallback drawing ops and conditional I2C code.

## Test and Build Signals
- Build matrix should include `CONFIG_FB_SAVAGE=y/m` alone, with `CONFIG_FB_SAVAGE_I2C`, with `CONFIG_FB_SAVAGE_ACCEL`, and with both options.
- Link success confirms the composite object wiring and optional symbol availability.
