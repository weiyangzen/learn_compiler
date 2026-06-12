# Research: sources/linux/arch/arm/boot/compressed/fdt_wip.c

## Purpose
This file imports the generic libfdt work-in-progress helper implementation into the ARM decompressor build.

## Important APIs/data structures
- It consists of `#include "../../../../lib/fdt_wip.c"`.

## Control flow
- There is no local control flow or API beyond what the included generic file provides.

## Dependencies
- Depends on the generic libfdt WIP helper source.

## Integration points
- Completes the embedded libfdt subset required by the decompressor's DT conversion and mutation code.

## Risks
- Local risk is minimal; downstream decompressor behavior follows the shared libfdt code.

## Test/build signals
- Successful linking of the decompressor's DT support indicates the wrapper is functioning.
