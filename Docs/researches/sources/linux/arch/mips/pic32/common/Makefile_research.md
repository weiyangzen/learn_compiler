# Research: sources/linux/arch/mips/pic32/common/Makefile

## Purpose
This Makefile defines the shared PIC32 common object list. It collects the reset and IRQ initialization sources that are used across PIC32 platforms.

## Important APIs/data structures
- `obj-y = reset.o irq.o`

## Control flow
At build time, Kbuild always compiles and links `reset.o` and `irq.o` when the enclosing PIC32 common directory is selected.

## Dependencies
- Inclusion by the parent `arch/mips/pic32/Makefile`.
- Standard Kbuild behavior.

## Integration points
- Ensures reboot/halt and IRQ initialization hooks are available to all PIC32 machine variants.

## Risks
- Very low complexity; the only real risk is symbol drift if one of the referenced source files is renamed or removed without updating the Makefile.

## Test/build signals
- Successful generation of `reset.o` and `irq.o` confirms the common PIC32 build path is active.
