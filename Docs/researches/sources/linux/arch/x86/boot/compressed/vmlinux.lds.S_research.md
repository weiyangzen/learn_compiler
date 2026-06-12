# Research: sources/linux/arch/x86/boot/compressed/vmlinux.lds.S

## Purpose
Linker script for the compressed kernel image. It fixes startup entry symbols, lays out the compressed data, text, rodata, optional SBAT section, data, BSS, and x86_64 page-table sections, and asserts that no forbidden dynamic-linkage artifacts leak into the boot stub.

## Important APIs/Data Structures
- `ENTRY(startup_64)` or `ENTRY(startup_32)` selects the compressed image’s first instruction.
- Section anchors `_head`, `_text`, `_rodata`, `_data`, `_bss`, `_pgtable`, and `_end` define the layout consumed by boot assembly and C code.
- Assertions on `.got`, `.plt`, `.rel*`, and `.rela*` enforce the no-runtime-relocation rule for the decompressor.

## Control Flow
The linker starts the image at address zero so startup assembly can use fixed assumptions, places compressed payload bytes in `.rodata..compressed`, then emits normal code and data sections. Optional `.sbat` content is page-aligned, x86_64 page tables are collected into `.pgtable`, and the script page-aligns `_end` so the compressed image size is well-defined. Final assertions fail the build if GOT, PLT, or relocation sections become non-empty.

## Dependencies
Depends on generic vmlinux linker macros plus x86 cache and page constants. The exact symbol names must match `header.S`, `misc.c`, and startup assembly expectations.

## Integration Points
This file is the memory-layout contract for the entire compressed boot image. Tools such as `mkpiggy.c`, boot headers, decompression code, and startup assembly all rely on the section order and exported anchors here.

## Risks
Any unexpected compiler or linker feature that introduces GOT/PLT or runtime relocations breaks the early boot model and is intentionally turned into a build failure. Small layout changes can also invalidate hard-coded assumptions in startup assembly.

## Test/Build Signals
Build signal is strong: the explicit `ASSERT` directives catch forbidden relocation machinery immediately. Runtime signal is successful decompression/startup with section symbols matching the addresses early boot code expects.
