# Research: sources/linux/arch/sh/math-emu/Makefile

## Purpose
- Declares the SH math-emulation object set and currently builds the software floating-point trap handler as `math.o`.

## Important APIs/Data Structures
- The file exposes a single build decision: `obj-y := math.o`.

## Control Flow
- Kbuild always includes `math.o` when the directory is selected by the architecture build.

## Dependencies
- Depends on the surrounding SH kernel trap/FPU configuration that decides whether the directory is entered.
- Kbuild selection visible in this file includes: obj-y	:= math.o.

## Integration Points
- Connects `math.c` into the trap table and FPU fault handling path.

## Risks
- If the directory wiring is wrong, FPU traps will fall through without emulation support.

## Test/Build Signals
- File size is 2 lines, which is a rough signal of maintenance complexity and review surface.
- The direct `obj-y` assignment is the build signal; failures appear as missing emulator symbols during link or trap handling.
