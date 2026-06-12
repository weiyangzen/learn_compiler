# Research: sources/linux/arch/powerpc/platforms/microwatt/Makefile

## Purpose
Declares the Microwatt platform object list for kbuild. It separates always-on setup/RNG code from optional SMP support.

## Important APIs/Data Structures
The file builds `setup.o` and `rng.o` unconditionally and `smp.o` under `CONFIG_SMP`. These lines define the compiled platform footprint.

## Control Flow
After configuration is resolved, kbuild includes the unconditional Microwatt objects and conditionally adds SMP support. This directly controls whether the platform can bring up secondaries or remains strictly single-core at build time.

## Dependencies
Depends on the Microwatt Kconfig symbol making the directory active and on standard `CONFIG_SMP` kbuild expansion. The object list matches the prototypes in `microwatt.h`.

## Integration Points
Connects the machine descriptor in `setup.c`, random-number setup in `rng.c`, and optional secondary CPU bring-up in `smp.c`. It is the concise build contract for the directory.

## Risks
Misplacing an object behind the wrong condition would silently remove required platform behavior, especially SMP startup hooks. Because the file is short, omissions are more dangerous than logic mistakes.

## Test/Build Signals
The main signal is the object set emitted by Microwatt builds with and without `CONFIG_SMP`. Successful linkage of the machine descriptor and optional SMP symbols validates the file’s role.
