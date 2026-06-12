# Research: sources/linux/arch/arm64/include/asm/mte-def.h

## Purpose
Defines the fundamental arm64 Memory Tagging Extension granule sizes, tag bit positions, per-page tag-storage sizing, and the assembler preamble needed to emit MTE instructions.

## Important APIs/Data Structures
Important constants are `MTE_GRANULE_SIZE`, `MTE_GRANULE_MASK`, `MTE_GRANULES_PER_PAGE`, `MTE_TAG_SHIFT`, `MTE_TAG_SIZE`, `MTE_TAG_MASK`, `MTE_PAGE_TAG_STORAGE`, and `__MTE_PREAMBLE`.

## Control Flow
There is no runtime flow; the header is a set of canonical constants used by both C and assembly code to interpret tagged addresses, compute per-page tag backing storage, and enable the assembler’s MTE instruction set extension when required.

## Dependencies
Depends on page-size macros and assembler preamble helpers.

## Integration Points
Used throughout arm64 MTE, KASAN HW tags, and KVM MTE world-switch code so all subsystems agree on granule size, top-byte tag layout, and storage sizing.

## Risks
These constants are architectural invariants. Any mismatch would corrupt tag extraction, storage indexing, or emitted instructions across all MTE-aware code.

## Test/Build Signals
Signals are consistent behavior across MTE subsystems and clean assembly/C compilation of MTE-enabled configurations.
