# Research: sources/linux/arch/powerpc/boot/dcr.h

## Purpose
This header centralizes Device Control Register accessors and register/bitfield definitions used by the PowerPC boot wrapper for IBM 4xx/44x hardware interrogation and fixups.

## Important APIs / Data Structures
The important APIs are the inline asm macros `mfdcr`, `mtdcr`, `mfdcrx`, and `mtdcrx`, plus helper accessors like `SDRAM0_READ()`, `SDRAM0_WRITE()`, `SDR0_READ()`, and `CPR0_READ()`. It also defines many register offsets and decode macros for SDRAM banks, EBC ranges, CPC/CPR clocks, MAL reset, and UART clock selectors. `sdram_bxcr[]` is a small shared constant table used by the SDRAM sizing code.

## Control Flow
The header itself has no runtime flow, but its macros are used heavily by `4xx.c` and some board wrappers to read controller state, compute memory sizes, derive clocks, and manipulate reset/configuration bits.

## Dependencies
It depends on PowerPC inline assembly support and on surrounding code that interprets the returned bitfields correctly.

## Integration Points
`4xx.c`, `bamboo.c`, `cuboot-katmai.c`, `cuboot-rainier.c`, `cuboot-sequoia.c`, `cuboot-taishan.c`, and related files consume these definitions. The header is therefore the hardware register vocabulary for this subset’s 4xx board support.

## Risks
Register and bitfield definitions are easy to get subtly wrong, and any mistake directly distorts memory sizing or clock derivation. Because this is early-boot code, failures often manifest as broken DT properties rather than clean crashes.

## Test / Build Signals
Build signal is successful compilation of all 4xx-related boot-wrapper files. Runtime signals are accurate device-tree fixups for clocks, RAM size, EBC ranges, and reset behavior on supported hardware.
