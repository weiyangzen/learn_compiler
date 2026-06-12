# Research: sources/linux/arch/m68k/include/asm/mac_baboon.h

## Purpose
Describes the PowerBook 190 "Baboon" custom IC as used for media-bay control and related interrupts.

## Important APIs/Data Structures
- Defines `BABOON_BASE` and `struct baboon`, which models media-bay control, status, and interrupt flag registers with padding matching the MMIO layout.
- Exports `baboon_present`, `baboon_register_interrupts()`, `baboon_irq_enable()`, and `baboon_irq_disable()`.

## Control Flow
- Platform code probes `baboon_present`, maps the structure at `BABOON_BASE`, and then uses the interrupt helpers to manage media-bay-related IRQs.

## Dependencies
- Depends on Macintosh platform support to map the device and decide whether the Baboon block exists.

## Integration Points
- Tied to PowerBook-specific IDE/media-bay handling and the Mac interrupt hierarchy.

## Risks
- Several bit meanings are marked unknown, so higher-level code must preserve undocumented bits carefully.
- The structure overlaps the IDE controller region, making accidental misuse of offsets especially dangerous.

## Test/Build Signals
- Build signal is successful PowerBook-specific compilation against the declared symbols.
- Runtime validation includes bay status-change interrupts and slot power-control behavior on supported hardware.
