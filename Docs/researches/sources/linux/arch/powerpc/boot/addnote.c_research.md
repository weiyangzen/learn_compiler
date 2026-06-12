# Research: sources/linux/arch/powerpc/boot/addnote.c

## Purpose
This host utility patches PowerPC bootable ELF images by adding PT_NOTE program headers expected by Open Firmware, including a CHRP note and an IBM RPA client configuration note.

## Important APIs / Data Structures
The important data structures are the static note payloads `descr[]` and `rpanote[]`, the endian-aware `GET_*` / `PUT_*` macros, and the ELF layout constants that abstract over ELF32 and ELF64. The main API is the `main()` function, which edits the ELF file in place.

## Control Flow
`main()` opens the target image, reads the initial bytes into `buf`, validates ELF magic/class/endian fields, finds the existing program-header table, checks for free zeroed space, writes two new PT_NOTE entries plus their note payloads, increments `e_phnum`, and writes the modified buffer back. It exits early on non-ELF input, pre-existing note entries, or insufficient padding space.

## Dependencies
It depends only on libc headers and on ELF layout assumptions encoded manually in this file. It is built as a host program from the boot-wrapper Makefile.

## Integration Points
The boot-wrapper packaging flow can invoke this tool for firmware formats that require the extra note metadata. It is a post-processing stage rather than part of the target runtime.

## Risks
The tool assumes the ELF header and program-header table fit in the 1 KB scratch buffer and that enough trailing zero space exists to insert notes. If image layout changes, the tool can fail or, in a worst case, patch an image incorrectly.

## Test / Build Signals
Build signal is successful host compilation of `addnote`. Runtime validation is an ELF image that firmware accepts and that now contains two PT_NOTE headers without corrupting the original executable segments.
