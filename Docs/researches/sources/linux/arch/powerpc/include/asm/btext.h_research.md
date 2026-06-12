# Research: sources/linux/arch/powerpc/include/asm/btext.h

## Purpose
Declares the boot-time text console interface used on PowerPC early display paths. It exposes minimal drawing and display-setup helpers used before the full console stack is available.

## Important APIs/Data Structures
Important APIs are `btext_find_display()`, `btext_update_display()`, `btext_setup_display()`, `btext_prepare_BAT()` on PPC32, `btext_map/unmap()`, `btext_drawchar/string()`, `btext_drawhex/text()`, `btext_clearscreen()`, `btext_flushscreen()`, and `btext_flushline()`.

## Control Flow
The header itself is declarative. Runtime consumers locate or configure a display, optionally prepare BAT mappings on PPC32, map the framebuffer region, and then write characters/strings or flush updates during early boot and diagnostics.

## Dependencies
Depends on early platform display code implementing the declared functions. `CONFIG_PPC32` changes whether BAT preparation is a real function or an empty inline stub.

## Integration Points
Integrated into early boot, low-level debug, and platform display bring-up for PowerPC systems that use the boot text console. It provides a lightweight alternative before regular console drivers are ready.

## Risks
Early-display code often runs before full MM/console infrastructure, so mapping and BAT assumptions are fragile. The PPC32/PPC64 split also means some paths may receive less routine testing.

## Test/Build Signals
Build signal is successful linkage against `btext.c` style implementations. Runtime signals are early boot text output, framebuffer updates, and low-level debug visibility on supported machines.
