# Research: sources/linux/arch/hexagon/kernel/head.S

## Purpose
This assembly file is the earliest Hexagon kernel entry point. It establishes the initial kernel mapping state, prepares a canonical segment table for the virtual machine monitor, clears `.bss`, preserves the external command line, and jumps into the higher-level C boot path.

## Important APIs/Data Structures
The exported entry symbol is `stext`, and the file also defines `external_cmdline_buffer`. It consumes generated offsets from `asm-offsets.h`, paging constants from `mem-layout.h`, `vm_mmu.h`, and `page.h`, and uses the prebuilt `swapper_pg_dir` from `vm_init_segtable.S`.

## Control Flow
The startup path computes the physical address of `swapper_pg_dir`, calculates how many 4 MB identity-mapped entries are needed to cover the loaded kernel image, patches the segment table entries, switches into the expected virtual mapping regime, zeroes `.bss`, and hands control to the normal init path. The implementation is register-centric and interleaves address arithmetic with VM operations because no C runtime exists yet.

## Dependencies
It depends on the generated offset header, on MMU constants and page geometry, and on linker-provided symbols such as `_end` and `stext`. It also relies on the virtual-machine interface conventions defined by `asm/hexagon_vm.h`.

## Integration Points
This is the first object listed in `kernel/Makefile`, so every Hexagon kernel image starts here. It integrates closely with `vm_init_segtable.S` for the page directory template and with `vmlinux.lds.S` for section symbols that delimit the data it clears and maps.

## Risks
Any error in early address translation, segment table setup, or `.bss` clearing can prevent boot entirely and will usually fail before useful diagnostics exist. Because this file mixes physical and virtual addressing explicitly, off-by-one or symbol-origin mistakes are especially dangerous.

## Test/Build Signals
Build signals include successful assembly against generated offsets and MMU macros. The practical runtime signal is whether the kernel reaches later init code at all; failures here tend to be immediate boot hangs or traps.
