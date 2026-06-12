# Research: sources/linux/drivers/cdrom/Makefile

## Purpose
This Makefile declares which CD-ROM driver objects are built from the `drivers/cdrom` directory, including the uniform CD-ROM layer and the optional GD-ROM driver.

## Important APIs/Data Structures
- Build mappings:
  - `CONFIG_CDROM -> cdrom.o`
  - `CONFIG_GDROM -> gdrom.o`

## Control Flow
There is no runtime control flow. Kbuild uses the `obj-$(CONFIG_...)` assignments to include the uniform CD-ROM layer and related drivers in the kernel or as modules.

## Dependencies
- Consumes Kconfig symbols defined elsewhere in the block/cdrom configuration menus.
- Depends on the corresponding source files being present and buildable.

## Integration Points
- `cdrom.o` provides the uniform helper layer used by low-level optical drivers.
- `gdrom.o` is built independently but lives in the same directory and is controlled here.

## Risks
- Small but central: incorrect mappings would remove the uniform layer entirely even if configuration enabled it.
- Because `cdrom.c` exports symbols consumed by other drivers, a build omission here has broad downstream impact.

## Test/Build Signals
- Build signal: selecting `CONFIG_CDROM` should produce `cdrom.o` or a module containing the uniform layer.
- Link signal: other optical drivers depending on `cdrom.c` exports will fail or load incorrectly if this mapping is wrong.
