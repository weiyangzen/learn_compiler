# Research: sources/linux/arch/parisc/lib/io.c

## Purpose
Provides out-of-line bulk programmed-I/O helpers that handle byte/word/long transfers and awkward buffer alignments correctly.

## Important APIs/Data Structures
- Functions: `insb()`, `insw()`, `insl()`, `outsb()`, `outsw()`, `outsl()`.

## Control Flow
The implementation is organized around insb, insw, insl, outsb, outsw, outsl. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/module.h>`, `<asm/io.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Exports symbols to the wider kernel: `insb`, `insw`, `insl`, `outsb`, `outsw`, `outsl`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Alignment-specialized transfer paths are easy to get wrong and can silently corrupt device I/O data.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
