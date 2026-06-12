# Research: sources/linux/drivers/video/sticore.c

## Purpose
This file is the core driver for HP PARISC STI graphics firmware. It discovers STI ROMs on native PARISC and PCI graphics devices, copies/cooks ROM data and fonts, initializes firmware global configuration, and exposes drawing primitives used by STI console support.

## Important APIs/Data Structures
Exported APIs include `sti_get_rom()`, `sti_call()`, and `sti_font_convert_bytemode()`. Console-facing drawing helpers include `sti_putc()`, `sti_set()`, `sti_clear()`, and `sti_bmove()`. Important state includes `default_sti`, `sti_roms[]`, `struct sti_struct`, `struct sti_cooked_rom`, cooked fonts, STI input/output parameter blocks, and command-line selections `sti=` and `sti_font=`.

## Control Flow
`sti_get_rom()` lazily calls `sti_init_roms()`, which registers PARISC and PCI STI drivers and picks a default ROM. Device probe paths try ROM addresses from firmware, HPA, PAGE0, or PCI ROM resources. `sti_try_rom_generic()` validates ROM signatures, handles PCI ROM indirection, reads byte- or word-mode ROMs, cooks font lists, initializes region/global configuration, disables overlapping PCI ROM windows, calls STI `init_graph`, inquires configuration, records the ROM, and logs device identity. Drawing helpers build firmware input blocks, handle 32-bit firmware calls on 64-bit kernels by using low-memory storage, call firmware in a spinlock, and retry while firmware returns busy status.

## Dependencies
The file depends on PARISC firmware/PDC calls, PCI, GSC reads, cache flushing, low-memory allocation constraints, Linux font support, and STI structures from `<video/sticore.h>`.

## Integration Points
It registers PARISC and PCI graphics drivers, exports firmware ROM access to console code, and uses boot parameters to select default display and fonts. Built-in Linux framebuffer fonts can replace STI ROM fonts when font support is available.

## Risks
Firmware calls require pointer ranges compatible with 32-bit STI ROMs; `sti_call()` warns and fails on overflow. ROM parsing and region mapping are hardware-specific and can fail for unsupported card revisions. The PCI remove callback is `BUG()`, indicating hot-remove is not supported. The viewed source contains duplicated/extra-looking text around `sti_clear()` and a duplicated comment in PCI ROM parsing; if present in the actual build, syntax or maintainability should be checked.

## Test/Build Signals
Build signals are PARISC/PCI device tables, exported symbols, and module metadata. Runtime validation requires PARISC hardware or emulation with STI ROMs, successful ROM discovery, `init_graph`/`inq_conf` calls, font selection, and visible console putc/clear/bmove behavior.
