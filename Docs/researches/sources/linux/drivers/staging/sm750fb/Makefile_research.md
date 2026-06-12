# Research: sources/linux/drivers/staging/sm750fb/Makefile

## Purpose
`Makefile` wires the SM750 framebuffer staging driver into kbuild. It maps `CONFIG_FB_SM750` to the final `sm750fb` module or built-in object and lists the component objects that make up that driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_FB_SM750) += sm750fb.o` tells kbuild to build `sm750fb.o` when the Kconfig symbol is enabled.
- `sm750fb-objs` lists the composite objects: `sm750.o`, `sm750_hw.o`, `sm750_accel.o`, `sm750_cursor.o`, `ddk750_chip.o`, `ddk750_power.o`, `ddk750_mode.o`, `ddk750_display.o`, and `ddk750_swi2c.o`.

## Control Flow
The file is declarative kbuild logic. When `CONFIG_FB_SM750=y`, the listed objects are linked into the built-in kernel image through `sm750fb.o`. When `CONFIG_FB_SM750=m`, the same composite object list is linked into the `sm750fb.ko` module. When disabled, none of these objects are built through this Makefile.

## Dependencies
The Makefile depends on `CONFIG_FB_SM750` from the local Kconfig file. The listed C files depend on kernel framebuffer, PCI, I/O, and SM750 register definitions. Within this subset, the Makefile specifically compiles the DDK support files that implement chip setup, power gating, display output selection, and mode timing.

## Integration Points
The composite object links higher-level framebuffer files (`sm750.o`, `sm750_hw.o`, acceleration and cursor code) with the DDK helper files (`ddk750_*`). `ddk750.h` aggregates the helper headers used by these implementation files. Kconfig controls this Makefile through `CONFIG_FB_SM750`.

## Risks
- Missing an object from `sm750fb-objs` can produce link failures only when the Kconfig option is enabled.
- Object order generally matters less for normal C symbols but can matter for special sections; changes should be made conservatively.
- Since the driver is a composite object, duplicate global symbols across any listed source file will break the final link.

## Test/Build Signals
- Build with `CONFIG_FB_SM750=m` should compile every listed object and link `sm750fb.ko`.
- Build with `CONFIG_FB_SM750=y` should link the composite object into the kernel image.
- A clean build should catch missing prototypes or unresolved symbols between DDK files and higher-level framebuffer code.
- Removing or renaming any listed source file should fail immediately in kbuild.
