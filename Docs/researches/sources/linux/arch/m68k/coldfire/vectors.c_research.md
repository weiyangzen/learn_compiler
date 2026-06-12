# Research: sources/linux/arch/m68k/coldfire/vectors.c

## Purpose
This file installs the high-level ColdFire trap and interrupt vector table. It assigns common handlers for most exception vectors, uses dedicated handlers for bus error and syscalls, and optionally installs a debug-interrupt trap.

## Important APIs/Data Structures
- `trap_init()`: main vector-table initialization function.
- External assembler handlers `buserr`, `trap`, `system_call`, and `inthandler`: first-level entry points installed into `_ramvec`.
- Optional `dbginterrupt_c()`: debug-interrupt C helper compiled when `TRAP_DBG_INTERRUPT` is enabled.
- `_ramvec[]`: live RAM vector table filled by this file.

## Control Flow
`trap_init()` iterates through vector ranges and fills most synchronous exception vectors with `trap`, hardware interrupt vectors with `inthandler`, and clears vector 255. It then assigns vector 2 to `buserr` and vector 32 to `system_call`. If debug-trap support is compiled in, vector 12 is redirected to `dbginterrupt`.

## Dependencies
The file depends on the RAM vector table established during early startup, assembler entry points from `entry.S` and related trap code, and optional debug support from `<asm/mcfwdebug.h>`.

## Integration Points
This file bridges startup code in `head.S` with runtime exception handling in `entry.S` and the generic IRQ layer. Without `trap_init()`, syscalls and most interrupts would not reach Linux handlers.

## Risks
The vector ranges are hard-coded and assume ColdFire exception layout. Any mismatch with CPU expectations or earlier firmware-installed vectors can cause traps to route incorrectly. Optional debug-trap support halts the CPU after dumping state.

## Test/Build Signals
- Built as part of common ColdFire support.
- Runtime validation is broad: syscalls, interrupts, and synchronous traps all depend on the vector layout installed here.
- No self-tests exist.
