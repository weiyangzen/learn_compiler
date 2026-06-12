# Research: sources/linux/arch/powerpc/include/asm/crashdump-ppc64.h

## Purpose
Declares the preserved low-memory backup window used by the PPC64 crashdump purgatory/trampoline path.

## Important APIs/data structures
`BACKUP_SRC_START`, `BACKUP_SRC_END`, and `BACKUP_SRC_SIZE` define a 64 KiB source region at the start of RAM.

## Control flow
There is no executable code. The constants are consumed by trampoline/purgatory code that copies or preserves the low-memory backup region during crash dump handling.

## Dependencies
The header is self-contained but comments tie it to `arch/powerpc/purgatory/trampoline_64.S`.

## Integration points
Used by PPC64 crashdump and kexec support.

## Risks
The comments document non-obvious assumptions: start/end/size must fit in 32 bits and be at least 8-byte aligned. Violating them would break low-level trampoline code.

## Test/build signals
Build signals include purgatory/trampoline code assembling with matching constants. Runtime confidence comes from successful PPC64 kdump capture.
