# Research: sources/linux/arch/m68k/amiga/cia.c

## Purpose
Implements Amiga CIA interrupt control and the bridge from CIA interrupt bits to Linux IRQ lines.

## Important APIs/Data Structures
Defines `struct ciabase`, instances `ciaa_base` and `ciab_base`, exported helpers `cia_set_irq()` and `cia_able_irq()`, irq chips `cia_irq_chip` and `auto_irq_chip`, handler `cia_handler()`, and `cia_init_IRQ()`.

## Control Flow
`cia_set_irq()` updates pending interrupt state and triggers the master custom interrupt if necessary. `cia_able_irq()` changes the enable mask. `cia_handler()` latches CIA interrupt status with local IRQs disabled, acknowledges the upstream custom interrupt, dispatches the primary CIA IRQ, then walks remaining bits and dispatches derived IRQs. `cia_init_IRQ()` registers the per-bit controller, clears/masks interrupts, overrides the relevant autovector line, and requests the shared handler.

## Dependencies
Depends on Amiga CIA and custom-chip register definitions, Linux IRQ core, and the m68k IRQ-controller helpers.

## Integration Points
Called from `amiints.c` for both CIAA and CIAB. Drivers for timers, serial, keyboard, and other CIA-backed devices rely on the IRQ domain created here.

## Risks
Shared CIA state is subtle: pending and enabled masks are tracked both in software and hardware. Races around checksum/ack semantics do not apply here, but interrupt ordering and master interrupt raising are fragile.

## Test/Build Signals
Built unconditionally for Amiga. Runtime signals are stable CIA timer/port interrupt delivery and proper sharing of auto-vector lines 2 and 6.
