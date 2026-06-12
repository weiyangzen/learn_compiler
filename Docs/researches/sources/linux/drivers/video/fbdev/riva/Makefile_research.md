# Research: sources/linux/drivers/video/fbdev/riva/Makefile

## Purpose
This Makefile builds the Riva framebuffer driver objects under `drivers/video/fbdev/riva`. It wires `CONFIG_FB_RIVA` to the composite `rivafb.o` module/object and conditionally adds I2C support when enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_FB_RIVA) += rivafb.o` makes the Riva fbdev driver build conditional on `CONFIG_FB_RIVA`.
- `rivafb-objs := fbdev.o riva_hw.o nv_driver.o` defines the base objects linked into `rivafb.o`.
- `ifdef CONFIG_FB_RIVA_I2C` appends `rivafb-i2c.o` when I2C support is configured.

## Control Flow
- There is no runtime control flow.
- Build flow is Kbuild-driven: if `CONFIG_FB_RIVA` is enabled, Kbuild links the listed objects into `rivafb.o`; if `CONFIG_FB_RIVA_I2C` is also set, the I2C object is included in that composite.

## Dependencies
- Depends on Kbuild variable semantics and the configuration symbols `CONFIG_FB_RIVA` and `CONFIG_FB_RIVA_I2C`.
- Depends on sibling source files `fbdev.c`, `riva_hw.c`, `nv_driver.c`, and optionally `rivafb-i2c.c` existing in the same directory, though this report does not research their contents.

## Integration Points
- Integrates the Riva fbdev driver into the kernel build under the fbdev video subtree.
- Conditional I2C object inclusion controls whether monitor/DDC-related Riva support is linked.

## Risks
- Missing any listed object source causes build failure when the corresponding config is enabled.
- I2C code is linked only by raw `ifdef CONFIG_FB_RIVA_I2C`; configuration dependencies must ensure required I2C symbols are available elsewhere.
- Object order is fixed and can matter for init/registration symbol resolution in composite drivers.

## Test/Build Signals
- `CONFIG_FB_RIVA=y/m` should produce `rivafb.o` from the three base objects.
- `CONFIG_FB_RIVA_I2C=y` should additionally link `rivafb-i2c.o`.
- `CONFIG_FB_RIVA` disabled should omit this directory's Riva driver from the build.
