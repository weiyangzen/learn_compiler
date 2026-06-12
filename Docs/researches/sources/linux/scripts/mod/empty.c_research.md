# Research: sources/linux/scripts/mod/empty.c

## Purpose
`empty.c` is a minimal compilation unit used to produce a target object for ELF configuration detection.

## Important APIs/Data Structures
It defines a single empty function `empty(void)`.

## Control Flow
There is no runtime control flow. Kbuild compiles it into `empty.o`; `mk_elfconfig` reads that object to infer target ELF properties.

## Dependencies
It depends only on the target compiler and Kbuild rule in `scripts/mod/Makefile`.

## Integration Points
`empty.o` is the input to generated `elfconfig.h`, which lets host-side `modpost` use the correct `Elf32` or `Elf64` types for target objects.

## Risks
LTO flags are removed for this object in the Makefile because LTO could change the object shape and break ELF probing.

## Test/Build Signals
The expected signal is a valid target object file that `mk_elfconfig` can parse.
