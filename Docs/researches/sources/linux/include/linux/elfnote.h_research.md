# Research: sources/linux/include/linux/elfnote.h

## Purpose
Provides C and assembler macros for embedding ELF notes into kernel objects and final kernel images.

## Important APIs/Data Structures
Assembler macros are `ELFNOTE_START`, `ELFNOTE_END`, and `ELFNOTE`. C macros are `ELFNOTE(size, name, type, desc)`, `ELFNOTE32()`, and `ELFNOTE64()`. C notes use an anonymous static structure with an ELF note header, aligned name bytes, and aligned descriptor.

## Control Flow
At compile/assembly time, macros place note records in `.note.<name>` sections. The linker later combines notes into output note sections/PT_NOTE metadata. There is no runtime execution path.

## Dependencies
Assembler mode uses section directives directly. C mode includes `uapi/linux/elf.h` and `linux/compiler.h`.

## Integration Points
Used by build metadata producers such as LTO info and architecture/kernel version notes. External tooling reads the resulting ELF notes.

## Risks
Alignment and section flag correctness matter for ELF consumers. `name` must be a literal suitable for section naming. Descriptor type and size are captured by value in C mode.

## Test/Build Signals
Signals include successful assembly and C compilation of note users, `readelf -n` validation, and linker preservation of `.note.*` content.
