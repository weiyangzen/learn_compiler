# Research: sources/linux/arch/powerpc/boot/cuboot-bamboo.c

## Purpose
This tiny wrapper adapts old-U-Boot board info for Bamboo boards and then hands control to the shared Bamboo initializer.

## Important APIs / Data Structures
The file uses `bd_t bd` and the `CUBOOT_INIT()` macro from `cuboot.h`. Its only meaningful function is `platform_init()`, which passes Ethernet address pointers into `bamboo_init()`.

## Control Flow
After copying the U-Boot board descriptor and setting up generic cuboot state, `platform_init()` immediately delegates to `bamboo_init(&bd.bi_enetaddr, &bd.bi_enet1addr)`. All later fixup registration, FDT init, serial setup, and exit behavior happen in `bamboo.c`.

## Dependencies
It depends on `44x.h`, `cuboot.h`, and `ppcboot.h`, plus the implementation of `bamboo_init()`.

## Integration Points
This file is the glue between old-U-Boot board-info layout and the shared Bamboo board support implementation.

## Risks
Because it is so thin, almost all risk is in the correctness of the delegated MAC-address pointers and the shared initializer. If board-info field layout changes, this file will pass the wrong data onward.

## Test / Build Signals
Build signal is successful linkage with `bamboo.o`. Runtime signals are whatever `bamboo_init()` produces: correct FDT, serial console, MAC aliases, and reset behavior.
