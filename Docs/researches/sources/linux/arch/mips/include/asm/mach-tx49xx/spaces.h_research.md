# Research: sources/linux/arch/mips/include/asm/mach-tx49xx/spaces.h

## Purpose
This header customizes the TX49xx virtual address-space layout by redefining the top of the fixmap region before pulling in the generic MIPS space definitions.

## Important APIs/data structures
- `FIXADDR_TOP`: set to `0xfefe0000` with casts that preserve the signed 32-bit address interpretation.
- Inclusion of `<asm/mach-generic/spaces.h>` delegates the rest of the address-space model to the generic implementation.

## Control flow
Compile-time only:
1. Define the TX49xx-specific `FIXADDR_TOP`.
2. Include the generic machine-space header.
3. Generic fixmap and address-space macros compile using the overridden constant.

## Dependencies
- Depends on the generic `asm/mach-generic/spaces.h` implementation.

## Integration points
- Affects fixmap placement used by low-level MMU code, early mappings, and architecture helpers.
- Complements TX49xx `ioremap` behavior by shaping the global virtual layout.

## Risks
- A wrong `FIXADDR_TOP` would cause overlapping virtual regions or broken early mappings.
- The cast pattern is subtle and intentionally preserves 32-bit sign behavior; refactoring it carelessly could change the resulting address.

## Test/build signals
- Build signal is correct preprocessing of generic space macros.
- Runtime signal is stable fixmap and early-boot mapping behavior on TX49xx kernels.
