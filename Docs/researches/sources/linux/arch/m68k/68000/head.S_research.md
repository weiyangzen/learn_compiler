# Research: sources/linux/arch/m68k/68000/head.S

## Purpose
Provides early boot for 68000-core non-MMU systems. It initializes CPU/SoC state, optional PLL/LCD/ROM copy paths, basic RAM metadata, clears BSS, and transfers control to `start_kernel`.

## Important APIs/Data Structures
Exports `_start`, `_rambase`, `_ramvec`, `_ramstart`, `_ramend`. Consumes Kconfig-defined constants such as `CONFIG_RAMBASE`, `CONFIG_RAMSIZE`, `CONFIG_VECTORBASE`, `CONFIG_ROMKERNEL`, `CONFIG_RAMKERNEL`, and `CONFIG_MEMORY_RESERVE`.

## Control Flow
Execution begins at `_start`, disables interrupts, optionally programs PLL and debug UART, performs ROM-specific SoC/LCD setup, optionally copies initialized data from ROM to RAM, fills the RAM location globals, optionally relocates a RAM-resident ROMFS, clears BSS, installs the initial thread stack, and jumps into `start_kernel`.

## Dependencies
Depends on generated linker symbols like `_etext`, `_sdata`, `__bss_start`, `__bss_stop`, and `init_thread_union`. Board-specific behavior is selected entirely by Kconfig symbols.

## Integration Points
Feeds early memory discovery to later arch code through the `_ram*` globals. `romvec.S` points reset execution here. LCD/logo handling ties to the boot logo headers included by `m68328.c`.

## Risks
This code hard-wires many SoC register addresses and boot assumptions. Mistakes in RAM/ROM sizing, ROMFS relocation, or BSS clearing will fail before diagnostics are available. Config combinations drive many mutually exclusive paths, so board-specific regressions are easy to hide.

## Test/Build Signals
Built as `head.o` from `arch/m68k/68000/Makefile`. Effective validation is successful boot on ROM and RAM kernel variants, especially UCSIMM/UCDIMM/Pilot/DragonEngine II configurations.
