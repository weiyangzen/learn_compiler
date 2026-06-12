# Research: sources/linux/arch/microblaze/mm/Makefile

## Purpose
Builds the MicroBlaze MM subsystem objects.

## Important APIs/Data Structures
`obj-y := consistent.o init.o pgtable.o mmu_context.o fault.o`

## Control Flow
Kbuild always links the five MM-related objects into the MicroBlaze architecture code.

## Dependencies
Depends on the presence of the listed MM implementation files.

## Integration Points
Feeds the architecture memory-management implementation used during boot, mapping, faults, and coherent DMA preparation.

## Risks
Any missing or misordered object here would remove core MM functionality from the architecture build.

## Test/Build Signals
Build signal is the fixed `obj-y` list.
