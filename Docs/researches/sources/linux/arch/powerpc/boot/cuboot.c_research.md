# Research: sources/linux/arch/powerpc/boot/cuboot.c

## Purpose
This file implements the generic old-U-Boot bootstrap shared by many PowerPC board wrappers. It converts raw register arguments from firmware into boot-wrapper loader state and initializes the simple allocator.

## Important APIs / Data Structures
The only function is `cuboot_init(unsigned long r4, unsigned long r5, unsigned long r6, unsigned long r7, unsigned long end_of_ram)`. It populates the global `loader_info` fields for initrd address/size and command line, then calls `simple_alloc_init()`.

## Control Flow
The function computes available RAM as `end_of_ram - _end`, records initrd and command-line information from firmware register arguments, and initializes the wrapper allocator to use nearly all remaining RAM except for a 1 MB reserve.

## Dependencies
It depends on boot-wrapper runtime headers, the global linker symbol `_end`, `loader_info`, and `simple_alloc_init()`. It also expects board-specific wrappers to pass the correct `end_of_ram`.

## Integration Points
Every `CUBOOT_INIT()` user in this subset ultimately calls into this function. It is the shared state-initialization layer beneath all old-U-Boot board wrappers.

## Risks
Allocator bounds depend on accurate RAM-end calculation from board-info data. If firmware passes a wrong memory size, the wrapper allocator can overlap reserved regions or waste usable RAM.

## Test / Build Signals
Build signal is linkage into the boot-wrapper library. Runtime signals include a valid command line, initrd visibility, and working early allocations in later wrapper code.
