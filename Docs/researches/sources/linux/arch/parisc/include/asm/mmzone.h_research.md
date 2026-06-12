# Research: sources/linux/arch/parisc/include/asm/mmzone.h

## Purpose
Minimal NUMA/zone header for PARISC memory management.

## Important APIs/Data Structures
Important macros/constants: `MAX_PHYSMEM_RANGES`.

## Control Flow
Compile-time constants/types only, feeding generic MM code when it specializes zone handling for the architecture.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Used during memory initialization and zone metadata setup.

## Risks
Wrong zone assumptions can distort memory topology and allocator behavior.

## Test/Build Signals
Signals are successful boot memory setup and sane zone reporting.
