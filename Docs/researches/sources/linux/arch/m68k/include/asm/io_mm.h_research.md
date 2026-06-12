# Research: sources/linux/arch/m68k/include/asm/io_mm.h

## Purpose
Implements MMU-enabled m68k I/O and ISA bridge access, translating logical ISA port or memory addresses into machine-specific bus mappings for Q40, Amiga PCMCIA, Atari ROM ISA, and related systems.

## Important APIs/Data Structures
- Defines bridge-specific address macros such as `Q40_ISA_IO_B`, `AG_ISA_IO_B`, and `ENEC_ISA_IO_B`.
- Exposes translation helpers `isa_itb()`, `isa_itw()`, `isa_itl()`, `isa_mtb()`, and `isa_mtw()`, plus ISA access macros like `isa_inb`, `isa_outw`, `isa_readb`, and `isa_writew`.

## Control Flow
- Compile-time configuration decides which bridges exist; runtime `switch(ISA_TYPE)` dispatch is used when `MULTI_ISA` support is enabled.
- Accessors compute translated addresses and then invoke raw endian-aware bus operations.

## Dependencies
- Includes `linux/compiler.h`, `asm/raw_io.h`, `asm/virtconvert.h`, `asm/kmap.h`, and optionally `asm/amigayle.h`.
- Relies on config guards such as `CONFIG_Q40`, `CONFIG_AMIGA_PCMCIA`, `CONFIG_ATARI_ROM_ISA`, and `CONFIG_ISA`.

## Integration Points
- Shared by drivers that still need ISA-style port or memory semantics on m68k.
- Interacts with platform code that sets `isa_type` and `isa_sex` when more than one bridge model can exist.

## Risks
- Address translation and endianness are tightly coupled; a wrong `ISA_SEX` or bridge type would produce silent device misprogramming.
- The file itself warns that `inX/outX` are ISA-only, so misuse by non-ISA drivers is an integration hazard.

## Test/Build Signals
- Build signals include correct compilation for each bridge combination and elimination of dead switch branches in single-ISA builds.
- Runtime tests should cover byte/word ordering, port translation, and bridge-specific devices on Q40, Atari, or Amiga paths.
