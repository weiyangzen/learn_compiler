# Research: sources/linux/arch/arm/boot/compressed/fdt_rw.c

## Purpose
This file imports the generic read-write libfdt implementation into the ARM decompressor build.

## Important APIs/data structures
- It consists of `#include "../../../../lib/fdt_rw.c"`.

## Control flow
- No local logic is present; behavior is inherited from the shared libfdt source.

## Dependencies
- Depends on the generic read-write libfdt implementation.

## Integration points
- Required by decompressor code that mutates the DT in place, especially `atags_to_fdt.c`.

## Risks
- Any shared libfdt semantic changes immediately affect decompressor DT mutation behavior.

## Test/build signals
- Successful DT mutation by decompressor helpers is the main runtime signal.
