# Research: sources/linux/arch/mips/include/asm/mach-db1x00/bcsr.h

## Purpose
Collects machine-specific constants, address-space definitions, register offsets, or override macros used by architecture code and low-level drivers. The header primarily serves as a compile-time map of platform conventions.

## Important APIs/Data Structures
Named enums: `enum bcsr_id`, `enum bcsr_whoami_boards`.
Declared or inline entry points: `bcsr_init()`, `bcsr_read()`, `bcsr_write()`, `bcsr_mod()`, `bcsr_init_irq()`.
Representative macros/constants: `_DB1XXX_BCSR_H_`, `DB1000_BCSR_PHYS_ADDR`, `DB1000_BCSR_HEXLED_OFS`, `DB1550_BCSR_PHYS_ADDR`, `DB1550_BCSR_HEXLED_OFS`, `PB1550_BCSR_PHYS_ADDR`, `PB1550_BCSR_HEXLED_OFS`, `DB1200_BCSR_PHYS_ADDR`, `DB1200_BCSR_HEXLED_OFS`, `PB1200_BCSR_PHYS_ADDR`, `PB1200_BCSR_HEXLED_OFS`, `DB1300_BCSR_PHYS_ADDR`.

## Control Flow
There is usually no direct runtime control flow in the header. Instead, callers use the constants to branch, size regions, compute addresses, or select register bits while executing machine initialization and device-driver paths.

## Dependencies
Depends on surrounding MIPS architecture headers and, when included, generic helper headers that supply the underlying mechanisms these constants parameterize.

## Integration Points
Integration points are low-level architecture setup, memory and I/O mapping code, and drivers that need exact platform constants rather than generic defaults.
Board support code, LED control, power/reset sequencing, PCMCIA setup, and CPLD-backed interrupt muxing all consume these offsets and board-specific bit definitions.

## Risks
The main risk is semantic drift between symbolic constants and the actual hardware or firmware contract. Since these definitions are reused widely, a single incorrect value can create broad initialization or I/O failures.

## Test/Build Signals
Build signal is broad compile coverage wherever the macros are consumed. Runtime signals vary by header type but typically show up as successful mapping, register access, address translation, or platform bring-up.
