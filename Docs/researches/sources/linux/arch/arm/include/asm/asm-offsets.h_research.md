# Research: sources/linux/arch/arm/include/asm/asm-offsets.h

## Purpose
Acts as the architecture include shim for the generated ARM assembly-offset definitions.

## Important APIs/data structures
- Sole content: `#include <generated/asm-offsets.h>`.

## Control flow
No executable control flow. Inclusion simply forwards consumers to the generated offset header.

## Dependencies
Depends on build generation of `generated/asm-offsets.h`.

## Integration points
Used by ARM assembly and low-level headers such as `assembler.h` to obtain C-structure offsets without hardcoding them.

## Risks
If the generated header is missing or stale, low-level assembly can misaddress kernel structures. This file itself is only a forwarding layer.

## Test/build signals
The signal is successful generation and inclusion of `generated/asm-offsets.h`.
