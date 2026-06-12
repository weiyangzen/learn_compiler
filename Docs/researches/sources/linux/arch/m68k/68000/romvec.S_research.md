# Research: sources/linux/arch/m68k/68000/romvec.S

## Purpose
Defines the ROM-resident exception/vector table for 68000 non-MMU ROM boots.

## Important APIs/Data Structures
Exports the `.romvec` section symbol `e_vectors` and references `_start`, `buserr`, `trap`, and `system_call`. The first longword is the initial stack pointer, followed by reset and exception vectors.

## Control Flow
This file does not execute sequentially as normal code. Instead, hardware reads the initial SP and reset PC from the table on boot, and later exception processing uses the table entries to branch to `buserr`, generic `trap`, or `system_call`.

## Dependencies
Depends on linker-provided addresses and Kconfig constants `CONFIG_RAMBASE` and `CONFIG_RAMSIZE`. It assumes corresponding handler labels are provided elsewhere in the arch code.

## Integration Points
Paired with `head.S` for reset entry and with generic trap handlers for exceptions. `Kconfig.machine` ROM options determine whether this object is linked.

## Risks
The vector table is static and sparse; wrong ROM addresses or missing handler symbols are fatal at reset time. Nearly all trap slots point to a generic handler, so nuanced fault differentiation happens elsewhere or not at all.

## Test/Build Signals
Built as `romvec.o` only when `CONFIG_ROM` is set in `arch/m68k/68000/Makefile`. Validation is successful ROM/XIP boot and correct early exception handling.
