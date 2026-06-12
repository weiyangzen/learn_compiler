# Research: sources/linux/arch/sparc/include/uapi/asm/fbio.h

## Purpose
Exports the large Sun framebuffer compatibility ABI for SPARC userspace, including device types, cursor/color-map structures, WID management, and device-specific ioctls for Creator/Leo/cg14 hardware.

## Important APIs/Data Structures
- `struct fbtype`, `struct fbcmap`, `struct fbsattr`, `struct fbgattr`, and `struct fbcursor` form the classic Sun framebuffer control ABI.
- Ioctls such as `FBIOGTYPE`, `FBIOPUTCMAP`, `FBIOGATTR`, `FBIOSVIDEO`, `FBIOSCURSOR`, `FBIOGCURMAX`, and `FBIO_WID_*` expose generic framebuffer control.
- Device-specific contracts include `FFB_*`, `MDI_*`, `LEO_CLUT*`, and the associated structures `mdi_cfginfo`, `fb_clut_alloc`, `fb_clut`, and `fb_clut32`.
- The many `FBTYPE_*` constants and mmap offsets (`MDI_*_MAP`, `LEO_*_MAP`) are part of the exposed ABI.

## Control Flow
Userspace discovers framebuffer properties, optionally manipulates color maps, video enable state, cursor state, WIDs, or device-specific tables, and may mmap device-specific regions using the exported offsets. The header itself is declarative but describes a multi-mode compatibility interface rather than one narrow ioctl family.

## Dependencies
Depends on `<linux/types.h>` and compiler annotations for user pointers.

## Integration Points
Consumed by SPARC framebuffer drivers and legacy graphics stacks that expect SunOS/Solaris-compatible control paths.

## Risks
Large ABI surface with legacy hardware-specific branches. Pointer-bearing structures such as `struct fbcmap` and `struct fbcursor` are sensitive to 32/64-bit userspace interpretation. The header also mixes generic framebuffer operations with old hardware-specific interfaces that modern code may not exercise often.

## Test/Build Signals
Build signal is exported-header compile coverage across graphics drivers and userspace. Runtime validation comes from ioctl/mmap compatibility on supported framebuffer devices.
