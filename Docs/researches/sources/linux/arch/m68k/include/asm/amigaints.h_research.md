# Research: sources/linux/arch/m68k/include/asm/amigaints.h

## Purpose
This header defines the Amiga interrupt numbering scheme and CIA interrupt-control helpers used by the m68k Amiga IRQ subsystem.

## Important APIs/Data Structures
The key API is the interrupt namespace: `IRQ_AMIGA_*` constants for serial, floppy, software, ports, copper, vblank, blitter, audio, and CIA-derived interrupts. It also defines raw Amiga interrupt-register bits like `IF_EXTER`, `IF_VERTB`, and `IF_TBE`, plus CIA ICR bits such as `CIA_ICR_TA` and `CIA_ICR_SETCLR`. Exported functions are `amiga_init_IRQ`, `cia_init_IRQ`, `cia_set_irq`, and `cia_able_irq`, with `ciaa_base` and `ciab_base` providing the CIA controller state.

## Control Flow
There is no inline code, but the intended flow is clear: platform IRQ init sets up the Amiga interrupt controller, CIA subcontrollers are initialized, and later code enables, disables, or acknowledges CIA interrupt sources through the exported helper functions rather than direct register pokes.

## Dependencies
The file depends on `asm/irq.h` for base IRQ numbering and on the CIA base structure definition declared elsewhere.

## Integration Points
It integrates with Amiga machine init, CIA timer handling, serial/floppy/audio/video interrupt handlers, and any driver that requests Amiga-specific IRQ lines.

## Risks
The header mixes Linux IRQ numbering with raw hardware bit definitions, so callers must not confuse symbolic IRQ IDs with controller bit masks. Incorrect CIA programming can mask unrelated interrupt sources because several events are multiplexed behind CIAA/CIAB.

## Test/Build Signals
Build-time validation is successful inclusion in Amiga IRQ code. Runtime signals are correct interrupt delivery for vblank, audio, floppy, serial, and CIA timer/service sources.
