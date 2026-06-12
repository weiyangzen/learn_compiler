# Research: sources/linux/arch/mips/include/asm/mach-generic/spaces.h

## Purpose
Collects machine-specific constants, address-space definitions, register offsets, or override macros used by architecture code and low-level drivers. The header primarily serves as a compile-time map of platform conventions.
For this platform, `spaces.h` is the machine-selected address-space policy header that adjusts constants or inherits the generic map used by low-level memory and I/O translation code.

## Important APIs/Data Structures
Representative macros/constants: `_ASM_MACH_GENERIC_SPACES_H`, `IO_SPACE_LIMIT`, `PHYS_OFFSET`, `CAC_BASE`, `IO_BASE`, `UNCAC_BASE`, `MAP_BASE`, `HIGHMEM_START`, `CKSEG0ADDR_OR_64BIT`, `CKSEG1ADDR_OR_64BIT`, `TO_PHYS`, `TO_CAC`.
Direct dependencies pulled in by the header: `linux/const.h`, `asm/mipsregs.h`.

## Control Flow
There is usually no direct runtime control flow in the header. Instead, callers use the constants to branch, size regions, compute addresses, or select register bits while executing machine initialization and device-driver paths.

## Dependencies
Depends on surrounding MIPS architecture headers and, when included, generic helper headers that supply the underlying mechanisms these constants parameterize.

## Integration Points
Integration points are low-level architecture setup, memory and I/O mapping code, and drivers that need exact platform constants rather than generic defaults.

## Risks
The main risk is semantic drift between symbolic constants and the actual hardware or firmware contract. Since these definitions are reused widely, a single incorrect value can create broad initialization or I/O failures.

## Test/Build Signals
Build signal is broad compile coverage wherever the macros are consumed. Runtime signals vary by header type but typically show up as successful mapping, register access, address translation, or platform bring-up.
