# Research: sources/linux/arch/powerpc/platforms/microwatt/microwatt.h

## Purpose
Provides the tiny shared interface for Microwatt platform helpers. It keeps setup and SMP files aligned on which initialization routines exist.

## Important APIs/Data Structures
Declares `microwatt_rng_init()` and `microwatt_init_smp()`. There are no macros beyond the include guard and no data-structure declarations.

## Control Flow
The header itself has no runtime flow. At compile time it allows `setup.c` to invoke RNG setup and optional secondary-CPU initialization without local extern declarations.

## Dependencies
Depends on the corresponding implementations in `rng.c` and `smp.c`. It also assumes consumers include it in contexts where init annotations and basic kernel types are already available.

## Integration Points
Included by the Microwatt platform C files and serves as the internal contract for platform bring-up sequencing. It is the only explicit shared header in the directory.

## Risks
The small size reduces complexity but increases the chance that new helper routines get added ad hoc elsewhere instead of through this interface. Prototype drift remains the primary maintenance concern.

## Test/Build Signals
Compile-time agreement between the header and the implementing files is the key signal. Both UP and SMP Microwatt builds exercise the declarations indirectly.
