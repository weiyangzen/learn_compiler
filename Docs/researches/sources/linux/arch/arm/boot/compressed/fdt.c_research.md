# Research: sources/linux/arch/arm/boot/compressed/fdt.c

## Purpose
This file makes the generic `lib/fdt.c` implementation available inside the ARM decompressor build.

## Important APIs/data structures
- It consists of `#include "../../../../lib/fdt.c"`.

## Control flow
- No local logic exists; all behavior is inherited from the generic embedded libfdt implementation.

## Dependencies
- Depends on the generic libfdt source under `lib/`.

## Integration points
- Built together with the other local libfdt wrappers when the decompressor needs DT mutation or inspection support.

## Risks
- Any upstream change in the generic `lib/fdt.c` implementation directly affects the decompressor build.

## Test/build signals
- Successful compilation of libfdt consumers such as `atags_to_fdt.c` and `fdt_check_mem_start.c` is the practical signal.
