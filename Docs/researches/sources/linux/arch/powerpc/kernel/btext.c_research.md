# Research: sources/linux/arch/powerpc/kernel/btext.c

## Purpose
Provides an early boot text renderer for PowerPC systems before the normal console stack is available, primarily for BootX/Open Firmware style framebuffers and early debug output.

## Important APIs/Data Structures
- Key macros: NO_SCROLL, __force_data
- Declared types: struct device_node
- Exported declarations: static void scrollscreen(void);; extern void rmci_on(void);; extern void rmci_off(void);; rmci_on();; rmci_off();; btext_map();; printk("boot stdout isn't a display !\n");; printk("trying %pOF ...\n", np);
- Main functions: rmci_maybe_on, rmci_maybe_off, btext_prepare_BAT, btext_unmap, btext_map, btext_initialize, btext_find_display, calc_base, btext_clearscreen, btext_flushscreen

## Control Flow
Initialization starts with `btext_find_display()`, which prefers the Open Firmware stdout node and falls back to opened display nodes. `btext_initialize()` reads width, height, depth, pitch, and framebuffer address properties, then `btext_map()` or the PPC32 BAT path establishes a usable mapping. Rendering flows through `calc_base()`, byte-depth-specific glyph drawers, `btext_drawchar()`, string/text helpers, and optional screen clearing or scrolling helpers. `udbg_init_btext()` exposes the facility to early debug output.

## Dependencies
- Includes: #include <linux/kernel.h>, #include <linux/string.h>, #include <linux/hex.h>, #include <linux/init.h>, #include <linux/export.h>, #include <linux/font.h>, #include <linux/memblock.h>, #include <linux/pgtable.h>, #include <linux/of.h>, #include <asm/sections.h>
- Notable compile-time symbols: NO_SCROLL, __force_data

## Integration Points
Depends on device-tree access, early MMU mapping helpers such as `ioremap_wc()`, BootX/Open Firmware property conventions, early debug hooks in `asm/udbg.h`, and font data from the generic kernel font layer. On PPC32 it also coordinates with early BAT setup used from head code.

## Risks
Framebuffer discovery is firmware-property driven and explicitly incomplete for PCI `reg` parsing, so portability is limited. Because it runs very early, mapping or depth mistakes can fail silently, scribble on memory, or leave early diagnostics unavailable.

## Test/Build Signals
Build signals come from `CONFIG_BOOTX_TEXT` and early-boot object compilation. Runtime signals are visible early-console output during firmware boot, successful fallback to non-stdout display nodes, and correct rendering on 8/16/32-bit framebuffers.
