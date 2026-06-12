# Research: sources/linux/arch/s390/purgatory/purgatory.lds.S

## Purpose
Defines the linker layout for the s390 purgatory image, fixing its entry point and arranging code,
data, and BSS in a minimal freestanding address space.

## Important APIs/Data Structures
Important constructs are `OUTPUT_FORMAT`, `OUTPUT_ARCH`, `ENTRY(purgatory_start)`, and the section
blocks `.head.text`, `.text`, `.rodata`, `.data`, `.bss`, plus the exported boundary symbols such as
`_head`, `_text`, `_data`, `_bss`, and `_end`.

## Control Flow
Control flow is linker-driven rather than runtime-driven: the script sets the link address to zero,
lays out the sections in a deterministic order, aligns BSS to 256 bytes and then 8 bytes for zeroing
convenience, and discards unwind/debug/ksymtab sections that are meaningless in purgatory.

## Dependencies
Depends on `asm-generic/vmlinux.lds.h` for common section macros and on the symbol names emitted by
the purgatory sources. The script assumes a tiny self-contained binary with no need for regular
kernel metadata sections.

## Integration Points
Integration is with the purgatory build rules and assembly entry code. The section and symbol names
are consumed by `head.S`, while the Makefile uses this script for both relocatable and symbol-
checking links.

## Risks
Risks are mainly layout-related: moving sections or keeping unwanted metadata could change offsets
expected by the assembly code or make the blob too large. Because the image runs outside the normal
kernel, linker-script mistakes have immediate runtime consequences.

## Test/Build Signals
Build signals are explicit in the Makefile rule that links `purgatory` with `-T purgatory.lds`.
There are no standalone tests beyond successful build and kexec execution.
