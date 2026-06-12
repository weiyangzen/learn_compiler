# Research: sources/linux/drivers/video/fbdev/via/global.h

## Purpose
`global.h` is the umbrella include and extern declaration hub for the VIA framebuffer driver. It gathers kernel headers, VIA driver subsystem headers, and declarations for global state shared across the composite `viafb.o`.

## Important APIs/data structures
The header includes fbdev, delay, PCI, I/O, userspace access, init, procfs, console, timer, OLPC detection, and VIA-local headers such as `debug.h`, `viafbdev.h`, `chip.h`, `accel.h`, `share.h`, `dvi.h`, `viamode.h`, `hw.h`, `lcd.h`, `ioctl.h`, `via_utility.h`, `vt1636.h`, and `tblDPASetting.h`.

It declares extern globals for platform flags, display layout, `offset_reg`, primary and secondary `struct viafb_par`/`struct fb_info` pointers, enabled device status, refresh rates, LCD mode settings, hotplug mode fields, primary device, and panel ID.

## Control flow
There is no runtime control flow. Compile-time control defines `machine_is_olpc(x)` as `0` on non-x86 systems and includes `<asm/olpc.h>` on x86.

## Dependencies
The header depends on many local VIA headers and therefore participates in broad include coupling. It relies on include guards to avoid recursion with `chip.h`, which includes `global.h`.

## Integration points
Almost every VIA fbdev source file includes `global.h`, making it the central integration point for shared types, constants, helper prototypes, and global variables. It allows files such as `hw.c`, `dvi.c`, and `accel.c` to access common state without local forward declarations.

## Risks
The umbrella pattern creates tight compile-time coupling: changes in any included local header can rebuild or break many VIA objects. The broad set of extern globals encourages hidden dependencies and makes initialization order important. The non-x86 `machine_is_olpc(x)` macro discards its argument and returns false, which is intentional but can hide code paths from non-x86 builds.

## Test/build signals
Build signals include successful compilation of all VIA fbdev objects after inclusion and no circular-include type failures. Runtime signals are indirect: globals defined in `global.c` must match declarations here and be initialized before any helper uses them.
