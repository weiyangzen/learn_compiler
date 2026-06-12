# Research: sources/linux/arch/hexagon/kernel/vmlinux.lds.S

## Purpose
This file defines the Hexagon kernel linker script. It arranges the final image sections, exposes key linker symbols used by early boot and memory code, and imports generic linker script structure while injecting Hexagon-specific page and stack constants.

## Important APIs/Data Structures
The script includes generic linker support plus architecture headers for `_PAGE_SIZE`, page offset, cache line size, and `THREAD_SIZE`. `ENTRY(stext)` sets the kernel entry symbol, and the script materializes layout symbols that early assembly and MM code rely on.

## Control Flow
There is no runtime control flow, but the script controls load-time and link-time placement of code, data, BSS, and special sections. That layout in turn governs the address arithmetic in `head.S`, `setup.c`, and `mm/init.c`.

## Dependencies
It depends on `asm-generic/vmlinux.lds.h`, generated `asm-offsets.h`, `mem-layout.h`, `cache.h`, and `thread_info.h`. The imported constants must stay aligned with the rest of the architecture build.

## Integration Points
This file feeds the final kernel link and therefore affects every Hexagon object, but it is especially coupled to `head.S` and memory initialization, which use symbols like `_end` and expect section boundaries to be meaningful. The Makefile marks the derived `vmlinux.lds` as always built.

## Risks
Linker-script mistakes can produce boot failures, overwritten sections, misaligned stacks, or incorrect reserved-memory boundaries that look like unrelated runtime bugs. Because the script shapes global layout, its blast radius is the entire architecture image.

## Test/Build Signals
The primary signal is successful final link of `vmlinux`. Runtime signals include correct early section clearing, sensible memory boundaries, and valid vector or entry placement at boot.
