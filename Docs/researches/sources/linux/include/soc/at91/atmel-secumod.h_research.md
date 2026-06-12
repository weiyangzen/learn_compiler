# Research: sources/linux/include/soc/at91/atmel-secumod.h

## Purpose
Provides the minimal register offset and bit definition needed for the Atmel security module RAM-ready status. It lets platform code test whether secure module RAM is ready.

## Important APIs/Data Structures
Defines `AT91_SECUMOD_RAMRDY` as the RAM-ready register offset and `AT91_SECUMOD_RAMRDY_READY` as bit 0. There are no functions or structures.

## Control Flow
A caller maps the security module register block, reads the RAM-ready register, and tests the READY bit before using dependent security-module RAM functionality.

## Dependencies
Uses the `BIT()` macro but does not include the defining header, so includers must already have Linux bit helpers available.

## Integration Points
Used by AT91 security-module or platform initialization code that coordinates secure RAM availability with later operations.

## Risks
The header is intentionally tiny; misuse risk is mostly around missing `BIT()` inclusion or polling the status without timeout. Treating READY as writable would be incorrect because the macro describes a status bit.

## Test/Build Signals
Build signals are successful compilation in users that already include bit helpers. Runtime signals include the READY bit becoming set before secure RAM access and timeout/error handling when it does not.
