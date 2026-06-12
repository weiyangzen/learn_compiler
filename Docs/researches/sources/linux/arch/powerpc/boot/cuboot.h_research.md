# Research: sources/linux/arch/powerpc/boot/cuboot.h

## Purpose
This header defines the common old-U-Boot bootstrapping API and a convenience macro used by multiple board wrapper entrypoints.

## Important APIs / Data Structures
It declares `cuboot_init(...)` and defines `CUBOOT_INIT()`, which copies the firmware `bd_t` structure from `r3` into a local static `bd`, then calls `cuboot_init()` with initrd, command-line, and RAM-end arguments derived from the board descriptor.

## Control Flow
Board wrappers invoke `CUBOOT_INIT()` near the start of `platform_init()`. That macro performs the data copy and immediately seeds generic wrapper state before board-specific FDT or clock fixups are installed.

## Dependencies
It assumes the including source defines a `static bd_t bd` and has access to firmware argument registers `r3`-`r7`, board-info layout from `ppcboot.h`, and `memcpy()`.

## Integration Points
This header is the compile-time glue between `cuboot.c` and every `cuboot-*` board wrapper in the subset.

## Risks
Because it is a macro, it depends on naming and scope conventions in every includer. Any wrapper that lacks the expected `bd` variable or uses different register conventions would break at compile time or worse, mis-bootstrap at runtime.

## Test / Build Signals
Successful compilation across all `cuboot-*` files is the main build signal. Runtime signals are consistent board-data copying and proper initialization of `loader_info`.
